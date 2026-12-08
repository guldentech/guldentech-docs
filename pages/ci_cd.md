# CI/CD with GitHub Actions

Self-hosted runners inside the cluster build your image, push it to Harbor and deploy it. They start when a job is
queued, and no cluster credentials are stored in GitHub.

```mermaid
flowchart LR
  G([git push]) --> R[Runner]
  R -->|build| B[BuildKit]
  B -->|push| H[(Harbor)]
  R -->|kubectl set image| D[Your Deployment]
  H -.->|pull| D
```

## 1. Get set up

1. Install the [GuldenTech GitHub App](https://github.com/apps/guldentech) on your org or account.
2. Email [guldentechjobs@gmail.com](mailto:guldentechjobs@gmail.com) your org or account name and the
   **Installation ID** (the number at the end of the app's settings URL).
3. We create your runner namespace (`<owner>-runners`) and a BuildKit service for building images.

## 2. Add runners and deploy access

Apply this once, with one `Role` + `RoleBinding` per app namespace the runner deploys to, and one
`RunnerDeployment` + autoscaler per repo:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: runner-deployer
  namespace: <owner>-runners
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: runner-deployer
  namespace: <app-namespace>
rules:
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "patch", "update"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: runner-deployer
  namespace: <app-namespace>
roleRef: { apiGroup: rbac.authorization.k8s.io, kind: Role, name: runner-deployer }
subjects:
  - { kind: ServiceAccount, name: runner-deployer, namespace: <owner>-runners }
---
apiVersion: actions.summerwind.dev/v1alpha1
kind: RunnerDeployment
metadata:
  name: <repo>-runner
  namespace: <owner>-runners
spec:
  template:
    spec:
      repository: <owner>/<repo>
      serviceAccountName: runner-deployer
      dockerEnabled: false
---
apiVersion: actions.summerwind.dev/v1alpha1
kind: HorizontalRunnerAutoscaler
metadata:
  name: <repo>-runner-autoscaler
  namespace: <owner>-runners
spec:
  scaleTargetRef: { kind: RunnerDeployment, name: <repo>-runner }
  minReplicas: 0
  maxReplicas: 2
  metrics:
  - type: TotalNumberOfQueuedAndInProgressWorkflowRuns
    repositoryNames: [<repo>]
```

```bash
rancher kubectl apply -f runners.yaml
```

## 3. Add the workflow

Add `HARBOR_USERNAME` and `HARBOR_PASSWORD` (your robot user) under the repo's **Settings → Secrets and variables →
Actions**, then:

```yaml
name: Build and deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: [self-hosted]
    steps:
      - uses: actions/checkout@v6
      - uses: docker/setup-buildx-action@v3
        with:
          driver: remote
          endpoint: tcp://buildkitd.<owner>-buildkit.svc.cluster.local:1234   # we send you this address
      - uses: docker/login-action@v4
        with:
          registry: harbor.guldentech.com
          username: ${{ secrets.HARBOR_USERNAME }}
          password: ${{ secrets.HARBOR_PASSWORD }}
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: harbor.guldentech.com/<project>/<image>:${{ github.sha }}
      - uses: azure/setup-kubectl@v4
      - run: |
          kubectl -n <app-namespace> set image deployment/<deployment> \
            <container>=harbor.guldentech.com/<project>/<image>:${{ github.sha }}
          kubectl -n <app-namespace> rollout status deployment/<deployment> --timeout=5m
```

## Limits

- Jobs can't run containers (`docker run`, service containers). Use `runs-on: ubuntu-latest` for those.
- A runner takes a minute or two to start, and jobs queue when many run at once.
- The runner can only get permissions you have, so it can't change Ingresses, network policies or namespaces.

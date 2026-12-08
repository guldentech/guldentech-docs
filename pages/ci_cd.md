# CI/CD with GitHub Actions

GuldenTech runs self-hosted GitHub Actions runners inside the cluster. A typical workflow builds your image, pushes it
to Harbor and rolls out the new version.

How it fits together:

- Runners are pods in your **runner namespace**, `<owner>-runners`, where `<owner>` is your GitHub org or account.
  They start when a job is queued and stop when it's done.
- Images are built by a rootless **BuildKit** service that we run for you. Runners don't run Docker themselves.
- To deploy, the runner uses `kubectl` with its own ServiceAccount. You choose which namespaces it may change. There's
  no kubeconfig or Rancher token stored in GitHub.

?> Your workflow builds, pushes and rolls out your Deployment. Namespaces, network rules and hostnames still come from
pull requests ([Namespaces](/pages/namespaces), [Hostnames](/pages/ingress)).

## 1. Get set up

1. Install the **GuldenTech GitHub App** on your org or personal account:
   [github.com/apps/guldentech](https://github.com/apps/guldentech).
2. Email [guldentechjobs@gmail.com](mailto:guldentechjobs@gmail.com) your GitHub org or account name and the
   **Installation ID**, the number at the end of the URL after you install the app:
   - personal: `https://github.com/settings/installations/<INSTALLATION_ID>`
   - org: `https://github.com/organizations/<org>/settings/installations/<INSTALLATION_ID>`
3. We create your runner namespace and your BuildKit service, and tell you when they're ready.

## 2. Let the runner deploy

The runner gets a ServiceAccount, `runner-deployer`, in your runner namespace. For each app namespace it should deploy
to, add a `Role` and a `RoleBinding` there:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: runner-deployer
  namespace: <owner>-runners
---
# One Role and RoleBinding per app namespace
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
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: runner-deployer
subjects:
  - kind: ServiceAccount
    name: runner-deployer
    namespace: <owner>-runners
```

```bash
rancher kubectl apply -f deploy-access.yaml
```

That's enough to roll out a new image and wait for it. To do more, add rules:

| Resource | apiGroup | Verbs | For |
|---|---|---|---|
| `deployments` | `apps` | `get`, `list`, `watch`, `patch`, `update` | Rolling out a new image and waiting for it |
| `configmaps` | `""` (core) | `get`, `create`, `update` | Managing app config |
| `secrets` | `""` (core) | `get` | Reading secrets in a job (use sparingly) |
| `pods` | `""` (core) | `get`, `list` | Checking pods and logs |
| `services` | `""` (core) | `get`, `create`, `patch`, `update` | Changing Services |

You can only give the runner permissions you have yourself. Ingresses, network policies and namespaces aren't among
them, so a Role that includes them (a wildcard `*` rule, for example) is refused. Those change by pull request.

## 3. Add a runner for each repo

Create a `RunnerDeployment` and an autoscaler for each repository, in your runner namespace:

```yaml
apiVersion: actions.summerwind.dev/v1alpha1
kind: RunnerDeployment
metadata:
  name: <repo>-runner
  namespace: <owner>-runners
spec:
  template:
    spec:
      repository: <owner>/<repo>
      serviceAccountName: runner-deployer   # lets jobs deploy (step 2)
      dockerEnabled: false                  # images are built by BuildKit (step 4)
---
apiVersion: actions.summerwind.dev/v1alpha1
kind: HorizontalRunnerAutoscaler
metadata:
  name: <repo>-runner-autoscaler
  namespace: <owner>-runners
spec:
  scaleTargetRef:
    kind: RunnerDeployment
    name: <repo>-runner
  minReplicas: 0
  maxReplicas: 2
  metrics:
  - type: TotalNumberOfQueuedAndInProgressWorkflowRuns
    repositoryNames:
    - <repo>
```

```bash
rancher kubectl apply -f runners.yaml
```

!> These must go in your runner namespace. The runner controller ignores them anywhere else.

## 4. Write the workflow

Use `runs-on: [self-hosted]` and point Buildx at your BuildKit service. This workflow builds, pushes and deploys on
every push to `main`:

```yaml
name: Build and deploy

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: [self-hosted]
    steps:
      - uses: actions/checkout@v6

      - name: Set up Buildx
        uses: docker/setup-buildx-action@v3
        with:
          driver: remote
          endpoint: tcp://buildkitd.<owner>-buildkit.svc.cluster.local:1234   # we send you this address

      - name: Log in to Harbor
        uses: docker/login-action@v4
        with:
          registry: harbor.guldentech.com
          username: ${{ secrets.HARBOR_USERNAME }}
          password: ${{ secrets.HARBOR_PASSWORD }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          push: true
          tags: harbor.guldentech.com/<project>/<image>:${{ github.sha }}

      - name: Install kubectl
        uses: azure/setup-kubectl@v4

      - name: Deploy
        run: |
          kubectl -n <app-namespace> set image deployment/<deployment> \
            <container>=harbor.guldentech.com/<project>/<image>:${{ github.sha }}
          kubectl -n <app-namespace> rollout status deployment/<deployment> --timeout=5m
```

Tagging with the commit SHA makes every deploy a real change, and shows which commit is running.

## 5. Add the Harbor secrets

In your repo, go to **Settings → Secrets and variables → Actions** and add your Harbor robot user:

| Secret | Value |
|---|---|
| `HARBOR_USERNAME` | Harbor robot user name |
| `HARBOR_PASSWORD` | Harbor robot user password |

Those are the only secrets you need. Deploy access comes from the ServiceAccount.

## Limits

- **No Docker inside jobs.** Steps that run containers (`docker run`, service containers, container actions) need
  GitHub-hosted runners (`runs-on: ubuntu-latest`). Building images works, through BuildKit.
- **Jobs can wait.** A runner usually starts a minute or two after a job is queued. Your runner namespace has a memory
  quota, so when many jobs run at once, the rest wait in GitHub's queue until a runner finishes.

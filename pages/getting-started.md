# Getting started

From nothing to a live website. Each step links to the details.

## 1. Ask for access

Email [guldentechjobs@gmail.com](mailto:guldentechjobs@gmail.com) with your name, your **GitHub username** and what
you want to run. Don't send passwords. You get a Rancher login, a Harbor project with a robot user, and an invite to
the **guldentech** GitHub organization.

## 2. Install the Rancher CLI

It runs `kubectl` for you, with no kubeconfig file: [Rancher CLI](/pages/rancher?id=rancher-cli).

## 3. Push your image

```bash
docker login harbor.guldentech.com        # robot user and password
docker build -t harbor.guldentech.com/<project>/<app>:<tag> .
docker push harbor.guldentech.com/<project>/<app>:<tag>
```

## 4. Create a namespace

Open a pull request that adds one ([Making a change](/pages/namespaces?id=making-a-change)).

## 5. Deploy

Once it's merged, create the [pull secret](/pages/harbor?id=pull-secret), then apply a Deployment and a Service:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: <namespace>
spec:
  replicas: 1
  selector:
    matchLabels: { app: myapp }
  template:
    metadata:
      labels: { app: myapp }
    spec:
      imagePullSecrets:
        - name: guldentech-harbor-registry
      containers:
        - name: myapp
          image: harbor.guldentech.com/<project>/<app>:<tag>
          ports:
            - containerPort: 8080
          resources:
            requests: { cpu: 50m, memory: 128Mi }
            limits: { memory: 256Mi }
---
apiVersion: v1
kind: Service
metadata:
  name: myapp
  namespace: <namespace>
spec:
  selector: { app: myapp }
  ports:
    - port: 80
      targetPort: 8080
```

```bash
rancher kubectl apply -f app.yaml
rancher kubectl -n <namespace> get pods     # wait for Running
```

## 6. Get a hostname

Another pull request puts a hostname on your Service ([Hostnames and domains](/pages/ingress)).

## Next

- Deploy on every push: [CI/CD](/pages/ci_cd)
- Keep files or a database: [Volumes and backups](/pages/storage)
- Something broken: [Troubleshooting](/pages/help)

# Getting started

This page takes you from nothing to a live website. Each step links to the page with the details.

```
visitor  →  Cloudflare  →  tunnel  →  your Service  →  your pods
```

Cloudflare answers the visitor (HTTPS, caching), a tunnel carries the request into the cluster, and Kubernetes sends it
to your app. You never deal with IP addresses or certificates.

## 1. Ask for access

Email [guldentechjobs@gmail.com](mailto:guldentechjobs@gmail.com) with:

- your name and your **GitHub username** (you log in to Rancher with GitHub)
- what you want to run, and the hostnames it needs
- whether you'll deploy from GitHub Actions (if so, see [CI/CD](/pages/ci_cd?id=_1-get-set-up) first)

!> Don't send passwords by email. We create your Harbor credentials and send them to you.

We talk through your use case, and if it fits you get:

- a Rancher project and a GitHub login ([Rancher](/pages/rancher))
- a Harbor project and a `robot` user to push and pull images ([Images](/pages/harbor))
- an invitation to the **guldentech** GitHub organization, so you can open pull requests
- a project folder in the `guldentech-k8s` repository, where your namespaces are defined

## 2. Install the Rancher CLI

It runs `kubectl` through Rancher, so you don't need a kubeconfig file. Setup takes two minutes:
[Rancher CLI](/pages/rancher?id=rancher-cli).

## 3. Build and push your image

```bash
docker login harbor.guldentech.com        # robot user and password
docker build -t harbor.guldentech.com/<project>/<app>:<tag> .
docker push harbor.guldentech.com/<project>/<app>:<tag>
```

Harbor scans every image you push for known vulnerabilities ([Images](/pages/harbor)).

## 4. Create a namespace

Namespaces are created by pull request, not in Rancher. Add a folder with a `config.yaml` for your app
([Making a change](/pages/namespaces?id=making-a-change)). If the app calls the internet or another namespace, add that
to the same file now ([Network rules](/pages/namespaces?id=network-rules)).

## 5. Deploy

Once the pull request is merged, create the image pull secret in the new namespace
([Pull secret](/pages/harbor?id=pull-secret)), then apply a Deployment and a Service:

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
rancher kubectl -n <namespace> get pods     # wait for STATUS Running
```

Need to keep files or a database? Add a volume ([Volumes and backups](/pages/storage)).

## 6. Get a hostname

Open a second pull request that puts a hostname on your Service. A minute or two after it's merged,
`https://<hostname>` works ([Hostnames and domains](/pages/ingress)).

## 7. Deploy automatically

Build, push and roll out on every push to `main` from GitHub Actions ([CI/CD](/pages/ci_cd)).

## 8. Back up your data

If your app has a volume, set up a backup and test a restore ([Backups](/pages/storage?id=backups)).

Something not working? See [Troubleshooting and status](/pages/help).

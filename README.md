# GuldenTech developer guide

GuldenTech runs your web apps on Kubernetes. You bring a container image. We provide the cluster, a web console, an
image registry, CI runners, HTTPS and DNS.

**New here? Start with [Getting started](/pages/getting-started).**

## What's on the platform

| | What it's for |
|---|---|
| [Rancher](https://console.guldentech.com/) | Web console and CLI for the cluster: your pods, logs and shells |
| [Harbor](https://harbor.guldentech.com/) | Private registry for your container images, with vulnerability scans |
| GitHub Actions runners | Build and deploy from GitHub, inside the cluster ([CI/CD](/pages/ci_cd)) |
| Cloudflare | HTTPS, DNS and caching in front of every site ([Hostnames and domains](/pages/ingress)) |
| [Status page](https://status.guldentech.com/) | Platform health, incidents and planned maintenance |

Underneath is a single-node [k3s](https://k3s.io) cluster. There's no failover: when the node restarts for
maintenance, your app is down until it's back.

## Who does what

| You | GuldenTech |
|---|---|
| Build your images and push them to Harbor | Runs the cluster, Rancher, Harbor and the runners |
| Write and apply your Deployments, Services, volumes and Secrets | Merges your pull requests for namespaces, network rules and hostnames |
| Open those pull requests in `guldentech-k8s` | Moves your domain to Cloudflare and manages its DNS |
| Set up backups for your volumes | Gives you backup storage |

## Kubernetes words used in this guide

| Word | Meaning |
|---|---|
| **Namespace** | A folder for one app's resources, with its own limits and network rules |
| **Deployment** | Runs your container and keeps it running; you change its image to deploy |
| **Service** | A stable in-cluster address for your pods; hostnames point at it |
| **Ingress** | Maps a hostname to a Service. We write these for you |
| **PVC** (volume) | Storage that survives a pod restart |
| **Secret** | Passwords and keys your app reads, kept out of your image |

New to Kubernetes? The official [Kubernetes basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/) tutorial
covers these in about an hour.

<hr>

![GuldenTech](_media/gt-words.jpg)

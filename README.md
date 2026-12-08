# GuldenTech developer guide

GuldenTech runs your web apps on Kubernetes. You bring a container image; we provide the cluster, a registry, CI
runners, HTTPS and DNS.

**New here? Start with [Getting started](/pages/getting-started).**

| Tool | For |
|---|---|
| [Rancher](https://console.guldentech.com/) | Web console for your apps: pods, logs, shells |
| [Harbor](https://harbor.guldentech.com/) | Your private image registry |
| [Status page](https://status.guldentech.com/) | Platform health and maintenance |

How a visitor reaches your app:

```mermaid
flowchart LR
  V([Visitor]) -->|HTTPS| CF[Cloudflare<br/>TLS, cache]
  CF -->|tunnel| S[Your Service]
  S --> P[Your pods]
```

It all runs on one server, so there's no failover: during maintenance your app is down until the server is back.

<hr>

![GuldenTech](_media/gt-words.jpg)

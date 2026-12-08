# Troubleshooting

First check [status.guldentech.com](https://status.guldentech.com/). If it's green, look at your pods:

```bash
rancher kubectl -n <namespace> get pods
rancher kubectl -n <namespace> describe pod <pod>   # the events at the bottom say why
rancher kubectl -n <namespace> logs <pod>
```

| You see | Fix |
|---|---|
| `ImagePullBackOff` | Create the [pull secret](/pages/harbor?id=pull-secret), check the image tag exists |
| No pods after `apply` | Over quota: lower `resources`, or ask for more |
| Connection refused or timed out | Missing [network rule](/pages/namespaces?id=network-rules) |
| Cloudflare error or 502 on your site | Pods not running, or a [hostname edit](/pages/ingress?id=publish-a-hostname) missing |
| Endless redirect | Trust the `X-Forwarded-Proto` header in your app |

To be alerted when your own site goes down, point a free monitor like [UptimeRobot](https://uptimerobot.com) at it.

Still stuck? Email [guldentechjobs@gmail.com](mailto:guldentechjobs@gmail.com).

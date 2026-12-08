# Troubleshooting and status

## Check the status page first

[status.guldentech.com](https://status.guldentech.com/) shows the health of the platform: the Cloudflare tunnels, the
ingress controller, Kubernetes, storage, backups, Rancher, Harbor and the GitHub Actions runners. It's checked every
minute, runs on Cloudflare (so it stays up when the cluster is down), and is where incidents and planned maintenance
are posted.

If it's all green, the problem is probably in your namespace. These commands show what Kubernetes thinks:

```bash
rancher kubectl -n <namespace> get pods
rancher kubectl -n <namespace> describe pod <pod>     # events at the bottom say why it isn't running
rancher kubectl -n <namespace> logs <pod>             # add --previous if it keeps restarting
rancher kubectl -n <namespace> get events --sort-by=.lastTimestamp
```

## Common problems

| What you see | Usual cause | Fix |
|---|---|---|
| Pod stuck in `ImagePullBackOff` | No pull secret, or a wrong image name or tag | Create the [pull secret](/pages/harbor?id=pull-secret) and check the image exists in Harbor |
| Pods never appear after `apply` | Over the namespace quota | `rancher kubectl -n <namespace> describe replicaset` names the limit; set smaller `resources`, or ask for more [quota](/pages/namespaces?id=making-a-change) |
| Pod `Pending` | Its volume or the quota | `describe pod` says which |
| Pod `CrashLoopBackOff` | The app exits on start | `logs --previous` shows the error |
| `OOMKilled` | The app used more memory than its limit | Raise `limits.memory` on the container |
| Connection refused or timed out between apps, or to the internet | A [network rule](/pages/namespaces?id=network-rules) is missing | Add it by pull request. Right after a deploy, wait a minute first |
| Site shows a Cloudflare error page or 502 | No running pods behind the Service, or the tunnel can't reach it | Check pods are running and both [hostname edits](/pages/ingress?id=publish-a-hostname) are merged |
| Site redirects forever | The app redirects to HTTPS itself | Make it trust `X-Forwarded-Proto` ([details](/pages/ingress?id=what-cloudflare-does-for-you)) |
| Changed file still looks old | Cloudflare cache | Use new file names for changed assets, or ask us to purge |
| Upload fails with 413 | Over Cloudflare's 100 MB limit | Upload in chunks |
| GitHub job waits for a runner | Runners are starting, or the runner quota is full | Wait; see [CI/CD limits](/pages/ci_cd?id=limits) |

## Monitor your own site

The status page checks the platform, not individual sites. To be alerted when your site goes down, use a free external
monitor such as [UptimeRobot](https://uptimerobot.com), pointed at your site's public URL (and a health endpoint if
your app has one).

## Still stuck?

Email [guldentechjobs@gmail.com](mailto:guldentechjobs@gmail.com) with your namespace, what you expected and what
happened.

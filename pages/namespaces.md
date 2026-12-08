# Namespaces and network rules

Each app lives in its own **namespace** inside your Rancher project. Every namespace starts from the same safe
defaults, and these settings live in the `guldentech-k8s` repository, not in Rancher. To create a namespace or change
its settings, you open a pull request and a GuldenTech admin merges it.

Only these settings go through a pull request. Your Deployments, Services and app code are yours: you apply them
yourself, and nobody reviews them.

## Defaults

| What | Default |
|---|---|
| Pod security | `baseline`: no privileged containers, host networking or ports, or `hostPath` volumes |
| Container defaults | A container that sets no resources gets 50m CPU / 64Mi memory requested and a 512Mi memory limit |
| Quota (per namespace) | 1 CPU and 1Gi memory requested, 2Gi memory limits, 10 pods, 10 volumes, 50Gi storage |
| Network | Everything is blocked, except DNS and traffic between pods in the same namespace |

Set `resources` on your containers. A pod that would go over the quota isn't created, and
`rancher kubectl -n <namespace> describe replicaset` says why.

## Network rules

Because everything is blocked by default, a connection your app needs fails until you allow it. Each exception is
one line in `config.yaml`:

| You need | Add to your `config.yaml` | And also |
|---|---|---|
| Your app calls the internet (an API, email, a package download) | `allowInternet: true` | |
| Your app calls another of your namespaces (a database) | `allowTo: [other-namespace]` | `allowFrom: [your-namespace]` in the other namespace's file |
| Visitors reach your site | `allowFrom: [cloudflare-tunnel-ingress]` | see [Hostnames and domains](/pages/ingress) |
| Backups to RustFS | `allowTo: [rustfs]` and `allowApiServer: true` | see [Backups](/pages/storage?id=backups) |
| Your app uses the Kubernetes API (an operator, a controller) | `allowApiServer: true` | |

A connection needs both ends open: the sender's `allowTo` and the receiver's `allowFrom`. `allowInternet` reaches
public addresses only, never the home network.

?> A pod that has just started can be refused for up to a minute, until the cluster learns its address. If a
connection fails right after a deploy, wait a minute and try again before changing anything.

## Making a change

You need a GitHub account in the **guldentech** organization (we invite you when you're onboarded). The repository,
[guldentech/guldentech-k8s](https://github.com/guldentech/guldentech-k8s), is private and you can't push to it
directly, so you propose changes from a fork.

1. **Fork** `guldentech/guldentech-k8s` on GitHub.
2. In your fork, edit your namespace's file:
   `clusters/gt-production-1/<your-project>/<namespace>/config.yaml`. `<your-project>` is the folder named after your
   Rancher project, and the folder name becomes the namespace name.

   For a **new namespace**, create the folder and a `config.yaml` that contains just:
   ```yaml
   networkPolicies: {}
   ```
   Then add only what differs from the defaults, for example:
   ```yaml
   allowInternet: true            # my app calls api.example.com
   quota: { limits.memory: 4Gi }  # more memory than the default quota
   networkPolicies: {}
   ```
3. **Open a pull request** against `guldentech/guldentech-k8s`. Say what you changed and why.
4. An admin checks that it only changes your settings, and merges it. The change reaches the cluster a minute or two
   later.

Change files under your own project folder. The only shared files you may touch are the lists the tables above point
to: adding your namespace to the `allowTo` of `System/cloudflare-tunnel-ingress/config.yaml` or the `allowFrom` of
`System/rustfs/config.yaml`. A pull request that changes anything else outside your folder (`defaults.yaml`,
`main.tf`, the workflows, another project) won't be merged.

!> You can't delete a namespace by removing its folder: the change is refused, because deleting a namespace deletes
everything in it. Ask us instead.

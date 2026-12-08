# Namespaces and network rules

Each app gets its own namespace. Namespaces, their limits and network rules live in the `guldentech-k8s` repository:
you change them with a pull request. Your Deployments and Services you apply yourself.

## Defaults

| | |
|---|---|
| Quota per namespace | 1 CPU and 1Gi memory requested, 2Gi memory limits, 10 pods, 50Gi storage |
| Containers without `resources` | 50m CPU / 64Mi requested, 512Mi limit |
| Pod security | No privileged containers, host networking or `hostPath` |
| Network | Everything blocked except DNS and traffic inside the namespace |

## Network rules

Add a line to your `config.yaml` for each connection your app needs:

| You need | Add |
|---|---|
| Calls to the internet | `allowInternet: true` |
| Calls to another namespace | `allowTo: [other]`, plus `allowFrom: [yours]` in the other's file |
| A website | see [Hostnames](/pages/ingress) |
| Backups | see [Backups](/pages/storage?id=backups) |

?> Right after a deploy, a new pod can be refused for up to a minute. Wait before changing rules.

## Making a change

```mermaid
flowchart LR
  F[Fork guldentech-k8s] --> E[Edit your config.yaml]
  E --> PR[Open a pull request]
  PR --> M{Admin merges}
  M --> C([Live in a minute or two])
```

1. **Fork** [guldentech/guldentech-k8s](https://github.com/guldentech/guldentech-k8s) (you're invited to the
   organization when onboarded).
2. Edit `clusters/gt-production-1/<your-project>/<namespace>/config.yaml`. For a new namespace, create the folder;
   the folder name is the namespace name. List only what differs from the defaults:
   ```yaml
   allowInternet: true            # my app calls api.example.com
   quota: { limits.memory: 4Gi }  # more memory
   networkPolicies: {}
   ```
3. **Open a pull request** saying what and why. An admin merges it, and it's live a minute or two later.

Only change your own project folder, plus the two shared lists the Hostnames and Backups pages mention.

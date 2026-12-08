# Rancher and the CLI

**[console.guldentech.com](https://console.guldentech.com)**: sign in with GitHub. It works once you're onboarded.

## Rancher CLI

Runs `kubectl` through Rancher, with no kubeconfig file. Every command in this guide uses it.

1. Install: `brew install rancher-cli` (or from [releases](https://github.com/rancher/cli/releases)).
2. In Rancher: avatar (top right) → **Account & API Keys** → **Create API Key**. Copy the Bearer Token; it's shown
   once. Treat it like a password.
3. Log in and pick your project:
   ```bash
   rancher login https://console.guldentech.com --token <bearer-token>
   rancher kubectl get pods -n <namespace>
   ```

## Kubeconfig (for helm)

Tools like `helm` need a kubeconfig file. In Rancher, open the cluster and click **Kubeconfig file**:

![The Kubeconfig file button in Rancher](../_media/dash.png)

It expires after 30 days; download a new one then.

## What you can do

Run apps, read logs, open shells, and manage your Secrets, ConfigMaps, volumes, Roles and backups. Namespaces, network
rules, hostnames and quotas are changed by [pull request](/pages/namespaces?id=making-a-change).

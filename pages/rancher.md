# Rancher and the CLI

**Open Rancher: [https://console.guldentech.com](https://console.guldentech.com)** and sign in with GitHub.

Rancher is the web console for the cluster. You have your own Rancher **project**, and your namespaces live inside it.
Use the console in your browser, or the Rancher CLI from your terminal.

!> Login only works once you've been onboarded ([Getting started](/pages/getting-started)). Until an admin adds your
GitHub account to a project, Rancher refuses the login.

## Rancher CLI

The [Rancher CLI](https://ranchermanager.docs.rancher.com/reference-guides/cli-with-rancher/rancher-cli) logs in with
an API key and runs `kubectl` through Rancher, so there's no kubeconfig file to download or edit. Every command in this
guide uses it.

1. Install it: `brew install rancher-cli` on macOS, or download it from the
   [Rancher CLI releases](https://github.com/rancher/cli/releases).
2. In the Rancher console, click your avatar (top right) → **Account & API Keys** → **Create API Key**. Give it a
   description and an expiry, and copy the **Bearer Token**. It's shown only once.
3. Log in, and pick your project when asked:
   ```bash
   rancher login https://console.guldentech.com --token <bearer-token>
   ```
4. Use it like `kubectl`:
   ```bash
   rancher context current                  # which cluster and project you're on
   rancher kubectl get pods -n <namespace>
   rancher kubectl logs deploy/<name> -n <namespace>
   rancher kubectl apply -f app.yaml
   ```

?> Treat the token like a password. If it leaks, delete it under **Account & API Keys**.

?> Set up before November 2026? Rancher moved from `rancher.dropbear-eel.ts.net` to `console.guldentech.com`. Log in
again with the command above.

## A kubeconfig file (for helm and other tools)

Some tools, such as `helm`, need a real kubeconfig. In Rancher, open the cluster and click the **Kubeconfig file**
button:

![The Kubeconfig file button in Rancher](../_media/dash.png)

The file works as downloaded. Save it somewhere private (for example `~/.kube/guldentech.yaml`) and point tools at it
with `--kubeconfig` or `KUBECONFIG`. It holds a token that expires after 30 days: treat it like a password, and
download a new one when it stops working.

## What you can do

You have the **Tenant** role in your project.

| You can | You can't |
|---|---|
| Run apps: Deployments, Services, pods, jobs | Create namespaces (pull request: [Making a change](/pages/namespaces?id=making-a-change)) |
| Read logs and open a shell in a pod | Write Ingresses or network policies (pull request) |
| Manage your Secrets, ConfigMaps and volumes | Change quotas (pull request) |
| Create Roles and RoleBindings, up to your own permissions | Add people to your project (ask us) |
| Back up and restore your volumes with k8up | |
| Read Ingresses, network policies, quotas and events | |

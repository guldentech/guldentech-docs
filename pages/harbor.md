# Images (Harbor)

[Harbor](https://harbor.guldentech.com/) is GuldenTech's private container registry. Your images live there, and the
cluster pulls them from there.

## Your project and robot user

When you're onboarded you get a Harbor **project** (`harbor.guldentech.com/<project>/...`) and a **robot user** that
can push and pull images in it. Use the robot user for `docker login`, CI and the cluster's pull secret.

```bash
docker login harbor.guldentech.com        # robot user and password
docker build -t harbor.guldentech.com/<project>/<app>:<tag> .
docker push harbor.guldentech.com/<project>/<app>:<tag>
```

?> Tag images with something that changes on every build, such as the commit SHA, rather than reusing `latest`. Then
every deploy is a real change, and you can tell which version is running.

## Pull secret

Your pods need a pull secret to download images from Harbor. Create it once in each namespace that runs your images:

```bash
rancher kubectl create secret docker-registry guldentech-harbor-registry \
    --docker-server=harbor.guldentech.com \
    --docker-username='<robot-user>' \
    --docker-password='<robot-password>' \
    -n <namespace>
```

Keep the single quotes: robot user names contain a `$`. Then reference it from your pods:

```yaml
spec:
  imagePullSecrets:
    - name: guldentech-harbor-registry
```

Without it, pods stay in `ImagePullBackOff`.

## Vulnerability scanning

Harbor scans every image when you push it, and rescans everything daily, for known vulnerabilities. Open your project
in Harbor and click an image tag to see the result, with the package and the version that fixes each finding. Most
findings go away when you rebuild on a newer base image.

Scanning only reports. It never blocks a push or a deploy.

# Images (Harbor)

[Harbor](https://harbor.guldentech.com/) holds your images. You get a project and a **robot user** for pushing and
pulling.

```bash
docker login harbor.guldentech.com
docker push harbor.guldentech.com/<project>/<app>:<tag>
```

Use a new tag for every build (the commit SHA works well), not `latest`.

## Pull secret

Create it once in each namespace, so pods can pull your images. Keep the single quotes: robot names contain `$`.

```bash
rancher kubectl -n <namespace> create secret docker-registry guldentech-harbor-registry \
    --docker-server=harbor.guldentech.com \
    --docker-username='<robot-user>' --docker-password='<robot-password>'
```

Then add `imagePullSecrets: [{ name: guldentech-harbor-registry }]` to your pod spec.

## Vulnerability scans

Harbor scans every image on push and daily. Click an image tag in Harbor to see what it found and which version fixes
it; rebuilding on a newer base image fixes most. Scans never block anything.

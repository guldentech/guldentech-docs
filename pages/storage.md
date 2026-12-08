# Volumes and backups

## Volumes

To keep files or a database across restarts, add a volume (PVC) with the `local-path` storage class:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: myapp-data
  namespace: <namespace>
  annotations:
    k8up.io/backup: "true"   # include in backups
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: local-path
  resources:
    requests:
      storage: 1Gi
```

Only one pod can use it at a time, so run one replica with `strategy: { type: Recreate }`. Deleting the PVC deletes
the data.

## Backups

Backups use [k8up](https://docs.k8up.io/k8up/2.16/), which copies your volumes to an S3 bucket.

1. Add `k8up.io/backup: "true"` to each PVC to back up (shown above).
2. Get a bucket and an access key:
   - **Your own (recommended):** any S3-compatible storage, such as Cloudflare R2, Backblaze B2 or AWS S3. It's off
     our server, so it survives losing it. Several have free tiers.
   - **Ours:** if you can't, email [guldentechjobs@gmail.com](mailto:guldentechjobs@gmail.com) for a bucket on our
     storage. It sits on the same server as your app, so it protects against mistakes, not against losing the server.
3. Open a pull request ([Making a change](/pages/namespaces?id=making-a-change)) adding to your `config.yaml`:
   - your own bucket: `allowInternet: true` and `allowApiServer: true`
   - ours: `allowTo: [rustfs]` and `allowApiServer: true`, plus your namespace in the `allowFrom` of
     `System/rustfs/config.yaml`
4. Create a [Schedule](https://docs.k8up.io/k8up/2.16/how-tos/schedules.html), with Secrets for the key and a restic
   password.

!> Save the restic password somewhere outside the cluster: without it the backups can't be read. Test a
[restore](https://docs.k8up.io/k8up/2.16/how-tos/restore.html) once.

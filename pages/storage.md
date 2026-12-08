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

Backups use [k8up](https://docs.k8up.io/k8up/2.16/). You set them up; we provide the storage.

1. Add `k8up.io/backup: "true"` to each PVC to back up (shown above).
2. Email [guldentechjobs@gmail.com](mailto:guldentechjobs@gmail.com) for a backup bucket and key.
3. Open a pull request ([Making a change](/pages/namespaces?id=making-a-change)): add `allowTo: [rustfs]` and
   `allowApiServer: true` to your `config.yaml`, and your namespace to `allowFrom` in
   `System/rustfs/config.yaml`.
4. Create a [Schedule](https://docs.k8up.io/k8up/2.16/how-tos/schedules.html), with Secrets for the key and a restic
   password.

!> Save the restic password somewhere outside the cluster: without it the backups can't be read. Test a
[restore](https://docs.k8up.io/k8up/2.16/how-tos/restore.html) once. Backups sit on the same server, so they don't
protect against losing it.

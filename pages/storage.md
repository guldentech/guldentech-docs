# Volumes and backups

## Volumes

To keep files or a database across restarts, give your app a volume (a PVC) with the `local-path` storage class. It's
a folder on the server's disk, so it's fast, and it's the only storage class offered to apps.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: myapp-data
  namespace: <namespace>
  annotations:
    k8up.io/backup: "true"   # back this volume up (see below)
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 1Gi
```

Mount it in your Deployment:

```yaml
    spec:
      containers:
        - name: myapp
          volumeMounts:
            - { name: data, mountPath: /data }
      volumes:
        - name: data
          persistentVolumeClaim: { claimName: myapp-data }
```

Good to know:

- One pod at a time uses the volume (`ReadWriteOnce`). Run one replica, and use `strategy: { type: Recreate }` so a
  deploy doesn't start the new pod while the old one still holds the volume.
- The size isn't enforced and can't be changed later; it counts against your quota of 50Gi of storage per namespace.
- Deleting the PVC deletes the data. Back it up.

## Backups

Backups use [k8up](https://docs.k8up.io/k8up/2.16/) (version 2.16), which copies your volumes to object storage
(RustFS) with restic. You set up and own your backups; we give you the storage.

!> The backups are on the same server as your app. They protect you from deleting or breaking data, not from losing the
server. For data you can't lose, keep a copy somewhere else too.

### Set up

1. **Mark the volumes.** Only PVCs with the annotation `k8up.io/backup: "true"` are backed up.
2. **Get a bucket.** Email [guldentechjobs@gmail.com](mailto:guldentechjobs@gmail.com) for a backup bucket. You get
   the bucket name and an access key for it. The endpoint is `http://rustfs-svc.rustfs.svc.cluster.local:9000`.
3. **Open the network** with a pull request ([Making a change](/pages/namespaces?id=making-a-change)):
   - your namespace's `config.yaml`: add `allowTo: [rustfs]` and `allowApiServer: true` (backup pods use the
     Kubernetes API);
   - `clusters/gt-production-1/System/rustfs/config.yaml`: add your namespace to `allowFrom`.
4. **Create two Secrets** in your namespace: the access key and secret key, and a restic password you choose.
5. **Create a Schedule** that points at those Secrets. Start from the k8up
   [Schedules guide](https://docs.k8up.io/k8up/2.16/how-tos/schedules.html). It runs your backups and prunes old ones.

!> **Keep a copy of the restic password outside the cluster.** Without it the backups can't be read, and nobody can
recover it for you.

### Before you rely on it

- **Restore once** into a scratch volume ([Restore](https://docs.k8up.io/k8up/2.16/how-tos/restore.html)). A backup
  you've never restored is only a guess.
- **Databases:** copying a database's files while it writes can give a broken copy. Back up a dump instead, with a
  [PreBackupPod](https://docs.k8up.io/k8up/2.16/how-tos/prebackuppod.html) or an
  [application-aware backup](https://docs.k8up.io/k8up/2.16/how-tos/application-aware-backups.html).
- **Quota:** backup pods count against your namespace quota. If backups don't start, ask us for more.
- **If a backup fails,** `rancher kubectl -n <namespace> get pods` shows the backup pod and `logs <pod>` says why. A
  refused connection usually means the network pull request isn't merged yet.

You can create Schedules, Backups, Restores and PreBackupPods yourself, and list Snapshots (the backups that exist).

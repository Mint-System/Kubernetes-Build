# Backup

All charts use [k8up](https://k8up.io/) for backup definitions.

You can enable backups with `k8up.enabled`. And if you have setup the S3 bucket secrets properly, your service will be backed up automatically.

## Concepts

k8up is a Kubernetes operator that runs [restic](https://restic.net/) jobs. The operator is installed once per cluster:

```bash
task install-k8up
```

The chart creates these resources when `k8up.enabled` is `true`:

- `Secret/backup-repo` holds the restic repository password. It is generated on the first deployment and reused afterwards.
- `Backup` runs a backup once for every volume of the release.
- `Schedule` runs a backup and a prune job on a cron schedule (optional, set with `k8up.schedule`).

The restic repository location is `<endpoint>/<bucket>/<ingress.host>`.

### Schedules

The `Schedule` resource uses a 6-field cron expression with seconds first. A nightly backup at 03:00 and a prune at 03:30 looks like this:

```yaml
k8up:
  enabled: true
  endpoint: https://sos-ch-gva-2.exo.io
  bucket: k8up.mintcloud.ch
  schedule: "0 0 3 * * *"
  pruneSchedule: "0 30 3 * * *"
```

### Rotation

Every restic snapshot is kept by default. The `prune` job from the `Schedule` applies the retention policy and deletes the snapshots that are no longer needed. The defaults keep 7 daily, 4 weekly, 6 monthly and 1 yearly backup:

```yaml
k8up:
  keepDaily: 7
  keepWeekly: 4
  keepMonthly: 6
  keepYearly: 1
```

### Volume selection

By default k8up backs up every `PersistentVolumeClaim` in the release namespace. To back up only annotated volumes, set `k8up.skipWithoutAnnotation: true` on the operator and annotate the claims that should be backed up:

```yaml
metadata:
  annotations:
    k8up.io/backup: "true"
```

### File ownership

The backup and prune pods run with a non-root user by default. If the application writes its files with a specific uid (for example `1001`) and restrictive permissions (`0600`), restic cannot read them and the backup finishes with errors even though it is marked `Succeeded`. Run the jobs as the volume owner:

```yaml
k8up:
  podSecurityContext:
    runAsUser: 1001
    runAsGroup: 1001
```

Always check the backup log for `errors`:

```bash
kubectl logs <backup-pod> | grep -i error
```

## Tutorial

The following section is meant to be tutorial and an example on how the backup and restore procedure works for the Remark42 chart.

Let's assume we have successfully deployed a Remark42 chart with these values:

```yaml
kind: Release
ingress:
  host: comment.example.com
image: umputun/remark42:v1.16.4
storageSize: 5Gi
k8up:
  enabled: true
  endpoint: https://s3.swiss-backup02.infomaniak.com
  bucket: default
  schedule: "0 0 3 * * *"
  podSecurityContext:
    runAsUser: 1001
    runAsGroup: 1001
```

The required secrets have been created:

- `remark42-secrets` holds the application secrets.
- `s3-credentials` holds the S3 access key (`username`) and secret (`password`).
- `backup-repo` holds the restic password and is created by the chart on the first deployment.

After the deployment of the Remark42 chart we list the pods. The backup runs as a `Schedule` job, so it is not started with the release:

```bash
$ kubectl get pods
NAME                                  READY   STATUS      RESTARTS   AGE
remark42-remark42-7c69f9cbdb-qw624    1/1     Running     0          2d
```

The `Schedule` object defines a nightly backup at 03:00 and a prune job at 03:30:

```bash
$ kubectl get schedule
NAME                AGE
remark42-schedule   16m
```

The scheduled job creates a `Backup` object. Once the job has run, the `Backup` is marked as completed:

```bash
$ kubectl get backup
NAME              SCHEDULE REF        COMPLETION   PREBACKUP              AGE
remark42-backup   remark42-schedule   Succeeded    NoPreBackupPodsFound   7m31s
```

Under the hood the k8up operator uses restic. Let's list the restic snapshots:

```bash
$ kubectl get snapshots
NAME       DATE TAKEN             PATHS                 REPOSITORY
ac1117da   2026-12-05T22:17:04Z   /data/data-remark42   s3:https://s3.swiss-backup02.infomaniak.com/default/comment.example.com
db17dafa   2026-12-05T22:19:01Z   /data/data-remark42   s3:https://s3.swiss-backup02.infomaniak.com/default/comment.example.com
```

Only the volume annotated with `k8up.io/backup: "true"` is backed up.

Always check the backup log. The pod can be marked `Succeeded` even though restic reported errors:

```bash
$ kubectl logs backup-remark42-backup-0-9slgj | grep -i error
```

An empty result means the backup is complete.

Now let's change something and execute a restore. Open the site and post a comment, then restore an earlier snapshot.

Now let's restore the snapshot `db17dafa`. Create a pvc for the restore:

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: restore-test-remark42
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
EOF
```

A freshly provisioned volume root is owned by `root`. The restore pod runs as uid `1001` and cannot create directories in it. Chown the volume root once:

```bash
kubectl run chown-root --rm -i --restart=Never --image=busybox \
  --overrides='{"spec":{"securityContext":{"runAsUser":0},"containers":[{"name":"chown","image":"busybox","command":["sh","-c","chown -R 1001:1001 /data && touch /data/.seed"],"volumeMounts":[{"name":"d","mountPath":"/data"}]}],"volumes":[{"name":"d","persistentVolumeClaim":{"claimName":"restore-test-remark42"}}]}}'
```

Then create the restore object to start the restore process:

```bash
kubectl apply -f - <<EOF
apiVersion: k8up.io/v1
kind: Restore
metadata:
  name: restore-test-remark42
spec:
  snapshot: db17dafa
  restoreMethod:
    folder:
      claimName: restore-test-remark42
  podSecurityContext:
    runAsUser: 1001
    runAsGroup: 1001
  backend:
    repoPasswordSecretRef:
      name: backup-repo
      key: password
    s3:
      endpoint: https://s3.swiss-backup02.infomaniak.com
      bucket: default/comment.example.com
      accessKeyIDSecretRef:
        name: s3-credentials
        key: username
      secretAccessKeySecretRef:
        name: s3-credentials
        key: password
EOF
```

Check the pods and you will see a restore pod:

```bash
$ kubectl get pods
NAME                                    READY   STATUS      RESTARTS   AGE
remark42-remark42-7c69f9cbdb-qw624      1/1     Running     0          2d
restore-restore-test-remark42-rr9gs     0/1     Completed   0          11s
```

Once the pods is completed so should the restore object.

```bash
$ kubectl get restores
NAME                    SCHEDULE REF   COMPLETION   AGE
restore-test-remark42                  Succeeded    105s
```

Always confirm that the restore actually copied data. The pod log ends with a summary line:

```bash
$ kubectl logs restore-restore-test-remark42-rr9gs | grep Summary
Summary: Restored 353 files/dirs (9.077 MiB) in 0:00
```

Then verify the content by mounting the restore volume next to the live volume and comparing them:

```bash
kubectl run verify-restore --rm -i --restart=Never --image=busybox \
  --overrides='{"spec":{"containers":[{"name":"verify","image":"busybox","command":["sh","-c","diff -r /restored /live"],"volumeMounts":[{"name":"r","mountPath":"/restored"},{"name":"l","mountPath":"/live","readOnly":true}]}],"volumes":[{"name":"r","persistentVolumeClaim":{"claimName":"restore-test-remark42"}},{"name":"l","persistentVolumeClaim":{"claimName":"data-remark42"}}]}}'
```

An empty output means the restored data matches the live data.

When the restore is verified, delete the `Restore` object and the test volume:

```bash
kubectl delete restore restore-test-remark42
kubectl delete pvc restore-test-remark42
```

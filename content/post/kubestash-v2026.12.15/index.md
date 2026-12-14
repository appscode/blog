---
title: Introducing KubeStash v2026.12.15
date: "2026-12-14"
weight: 10
authors:
- Pulok Saha
tags:
- backup
- disaster-recovery
- kubernetes
- kubestash
- oracle
- restore
- s3
- security
---

We are pleased to announce the release of [KubeStash v2026.12.15](https://kubestash.com/docs/v2026.12.15/setup/). This release brings **S3 Object Lock (WORM) support** so your backups survive ransomware and leaked credentials, **automatic cleanup of Oracle RMAN backup pieces** when a repository is wiped, **Oracle manifest restore**, and **one accessor per local `BackupStorage`**. You can check out the full changelog [HERE](https://github.com/kubestash/CHANGELOG/blob/master/releases/v2026.12.15/README.md). In this post, we'll highlight the key changes.

---

### Quick highlights
- Added **S3 Object Lock (WORM)** support to `BackupStorage` through `spec.objectLock`, with an `ObjectLockVerified` condition and a `status.objectLock` report of what the bucket actually enforces.
- Deleting a `WipeOut` **Oracle** `Repository` now also deletes the **RMAN backup pieces** from the bucket.
- Added **Oracle manifest restore** (`spec.manifestOptions.oracle`).
- Every local (`provider: local`) `BackupStorage` now gets its **own accessor**, so several local storages can live side by side in one namespace.
- KubeDB's PostgreSQL, MySQL and MariaDB operators now **derive the WAL/binlog retention** of an archiver from its `RetentionPolicy`.
- Dropped an unused `Endpoints` permission from the backup, restore and verify job roles.

---

### What's New

#### S3 Object Lock (WORM) for Backups

A backup is only as good as its ability to survive the incident that made you need it. In a ransomware attack or a leaked-credential incident, the attacker's first move is often to delete or overwrite your backups. **S3 Object Lock** makes objects *write once, read many* (WORM): until an object's retention time passes, nobody can delete or overwrite that version.

KubeStash now understands Object Lock. It reads the lock configuration of your bucket, reports it in the `BackupStorage` status, and, when you ask it to, **refuses to use a bucket that is not locked the way you require**. Object Lock is supported on the **S3 provider**.

**1. Prepare the bucket.** Object Lock must be enabled on a versioned bucket, and it is easiest to turn on when the bucket is created. Use `COMPLIANCE` mode, because `GOVERNANCE` mode can be bypassed by anyone holding the `s3:BypassGovernanceRetention` permission, such as a leaked key:

```bash
$ aws s3api create-bucket --bucket kubestash-worm-backups --region us-east-2 \
    --create-bucket-configuration LocationConstraint=us-east-2 \
    --object-lock-enabled-for-bucket

$ aws s3api put-object-lock-configuration --bucket kubestash-worm-backups \
    --object-lock-configuration \
    '{"ObjectLockEnabled":"Enabled","Rule":{"DefaultRetention":{"Mode":"COMPLIANCE","Days":1}}}'
```

The default retention is the lock length applied to every new object (at least one day). The credentials KubeStash uses need one extra permission on top of the usual object read, write and list permissions: `s3:GetBucketObjectLockConfiguration`.

**2. Require the lock in the `BackupStorage`.** The new `spec.objectLock` field makes Object Lock mandatory:

```yaml
apiVersion: storage.kubestash.com/v1alpha1
kind: BackupStorage
metadata:
  name: worm-storage
  namespace: demo
spec:
  storage:
    provider: s3
    s3:
      bucket: kubestash-worm-backups
      endpoint: https://s3.us-east-2.amazonaws.com
      region: us-east-2
      prefix: demo-cluster
      secretName: s3-secret
  usagePolicy:
    allowedNamespaces:
      from: All
  default: false
  deletionPolicy: Delete
  objectLock:
    required: true        # the bucket must have Object Lock enabled
    mode: Compliance      # ... and use this mode (Compliance or Governance)
```

- With `required: true`, the `BackupStorage` **will not become `Ready`** if the bucket has no Object Lock. With `mode` set, it will not become `Ready` if the bucket uses a different mode.
- `Governance` mode is accepted, but the admission webhook warns you, because a user with the bypass permission can remove its retention. Use `Compliance` for ransomware protection.
- `objectLock` is allowed only for the `s3` provider.
- Leave `objectLock` out and nothing changes. Existing `BackupStorage` resources keep working.

**3. Check what KubeStash found.** The result is reported in the status:

```bash
$ kubectl -n demo get backupstorage worm-storage -o yaml
```

```yaml
status:
  conditions:
    - type: ObjectLockVerified
      status: "True"
      reason: ObjectLockEnabled
  objectLock:
    enabled: true
    mode: Compliance
    defaultRetention: 24h0m0s
```

When verification fails, the `ObjectLockVerified` condition carries the reason: `ObjectLockNotEnabled`, `ObjectLockModeMismatched`, `ObjectLockCheckFailed` or `ObjectLockNotSupported`. Your `BackupConfiguration`, `RetentionPolicy` and `RestoreSession` resources need no changes. KubeStash also sends a `Content-MD5` checksum on uploads, because Object Lock buckets require one.

**Make the protection last: two bucket settings.** The lock starts when each object is uploaded. KubeStash does not extend it, and a restic repository keeps reading old files (`config`, keys, old data packs) for as long as a snapshot needs them. So on its own, Object Lock does not stop someone holding the backup credentials from deleting every version older than the retention period. In our tests, with a 24-hour lock, deleting all versions removed everything older than 24 hours. We recommend two bucket-side settings for every production bucket.

*A lifecycle rule that keeps deleted data for N days.* S3 counts "noncurrent" time from the moment a version is deleted or overwritten, not from its upload, so anything an attacker deletes or overwrites stays recoverable for N days. **N is your recovery window.** Choose it longer than your realistic detection time (we suggest 7 to 30 days):

```json
{"Rules":[{"ID":"keep-deleted-N-days","Status":"Enabled","Filter":{},
  "NoncurrentVersionExpiration":{"NoncurrentDays":30},
  "Expiration":{"ExpiredObjectDeleteMarker":true},
  "AbortIncompleteMultipartUpload":{"DaysAfterInitiation":7}}]}
```

```bash
$ aws s3api put-bucket-lifecycle-configuration --bucket kubestash-worm-backups \
    --lifecycle-configuration file://lifecycle.json
```

*A bucket policy that denies the backup user the destructive actions.* KubeStash and restic only need a plain delete, which adds a delete marker, so backups, retention pruning and restores keep working with this deny in place. Create the lifecycle rule first, or you won't be able to change it afterwards with the backup user:

```json
{"Version":"2012-10-17","Statement":[{
  "Sid":"DenyVersionDeleteAndPolicyChanges","Effect":"Deny",
  "Principal":{"AWS":"arn:aws:iam::<account>:user/<backup-user>"},
  "Action":["s3:DeleteObjectVersion","s3:PutLifecycleConfiguration","s3:PutBucketPolicy",
            "s3:DeleteBucketPolicy","s3:PutBucketVersioning","s3:PutBucketObjectLockConfiguration"],
  "Resource":["arn:aws:s3:::kubestash-worm-backups","arn:aws:s3:::kubestash-worm-backups/*"]}]}
```

**What this protects against.** We ran the following with the backup credential acting as the attacker, with both settings in place:

| Attacker action | Result |
|---|---|
| Delete every version permanently, after the lock had expired | Refused for every object. |
| Plain delete of the whole prefix | Allowed, but it only adds delete markers: data is hidden, not destroyed. |
| Undo its own delete markers | Refused. |
| Overwrite objects (data packs, index, `config`, key, KubeStash metadata) with junk | Allowed, because it is a normal write, but the original versions stay behind. |
| Change the lifecycle rule or the bucket policy | Refused. |

KubeStash makes the damage visible. After overwriting some data packs, the next backup session failed in its retention step with a restic error and the `Repository` showed `integrity: false`. Alert on a failed `BackupSession` or `integrity=false`.

**Recovering after an attack.** Use a separate admin identity that is not named in the deny.

- *Data was deleted.* Remove only the delete markers created since the attack began, and the objects come back.
- *Data was overwritten.* Roll the prefix back to its exact state at a time `T` just before the attack: copy each key's version at `T` forward as the new current version, and hide keys that did not exist at `T` with a plain delete. Backups up to `T` restore normally; backups taken after `T` are lost. Pick `T` early rather than late, because restic repositories only grow, so rolling back further costs backups but never correctness.
- In our test, three rounds of overwrites hit the data packs, the index, `config`, the key file and the KubeStash metadata. A restore of the last good snapshot failed with `invalid data returned`. After rolling back to a time just before the attack, the same restore succeeded and all 20 table checksums matched.

**Upgrading.** Helm does not update CRDs, so apply the new `BackupStorage` CRD yourself before or after `helm upgrade`:

```bash
$ kubectl apply --server-side --force-conflicts -f crds/storage.kubestash.com_backupstorages.yaml
```

> **Tested on AWS S3 only.** Other S3-compatible providers (MinIO, Ceph) and non-S3 providers were not tested. Locked objects cannot be wiped before their retention ends, so a `WipeOut` deletion policy on a Compliance bucket was not tested either. Object Lock does not protect against someone with admin rights on the bucket or account who removes the deny policy, or against not noticing for N days, after which your own lifecycle rule purges the old versions.

---

#### Oracle: Clean Up RMAN Backup Pieces on `WipeOut`

KubeStash's Oracle physical backup uses RMAN, which writes its backup pieces at the **bucket root**, outside the `Repository`'s own path. That meant deleting a `WipeOut` Oracle `Repository` removed the `Snapshot` objects, but the RMAN data could be left behind in the bucket, quietly costing you storage.

Now, when a `Repository` that holds Oracle snapshots is deleted with `deletionPolicy: WipeOut`, KubeStash first runs a **cleaner Job** from the Oracle plugin. The Job deletes the RMAN backup pieces identified by the `Repository`'s `Snapshot`s, and only then does the `Repository` finish deleting. A failed run is retried with backoff, and the progress is visible on the `Repository` as the **`OracleDataCleaned`** condition:

```yaml
apiVersion: storage.kubestash.com/v1alpha1
kind: Repository
metadata:
  name: oracle-s3-repo
  namespace: demo
spec:
  appRef:
    apiGroup: kubedb.com
    kind: Oracle
    name: sa-test
    namespace: demo
  storageRef:
    name: s3-storage
    namespace: demo
  path: /oracle
  deletionPolicy: WipeOut        # the RMAN backup pieces are now deleted too
```

```bash
$ kubectl -n demo delete repository oracle-s3-repo
$ kubectl -n demo get repository oracle-s3-repo -o jsonpath='{.status.conditions[?(@.type=="OracleDataCleaned")]}'
```

The condition moves through `OracleDataCleanupRunning`, then `OracleDataCleanupSucceeded`, or `OracleDataCleanupFailed` with the failing Job and its message. Repositories of other databases are not affected.

#### Oracle: Manifest Restore

`RestoreSession` can now restore the **Kubernetes manifests** of an Oracle database, as it already does for other KubeDB databases. Select what to restore with `spec.manifestOptions.oracle`:

```yaml
apiVersion: core.kubestash.com/v1alpha1
kind: RestoreSession
metadata:
  name: oracle-manifest-restore
  namespace: demo
spec:
  target:
    apiGroup: kubedb.com
    kind: Oracle
    namespace: demo
    name: sa-test
  dataSource:
    repository: oracle-s3-repo
    snapshot: latest
    encryptionSecret:
      name: encrypt-secret
      namespace: demo
  addon:
    name: oracle-addon
    tasks:
      - name: manifest-restore
  manifestOptions:
    oracle:
      restoreNamespace: demo-restored   # where the manifests are applied
      db: true                          # restore the Oracle object
      dbName: sa-test-restored          # new name for the Oracle object
      authSecret: true                  # restore the auth Secret
      authSecretName: sa-test-restored-auth
```

---

#### One Accessor per Local `BackupStorage`

KubeStash uses a small **accessor** Deployment to reach local (`provider: local`) storage, for example when you run `kubectl kubestash download`. Until now, every local `BackupStorage` in a namespace shared a single accessor and a single `ServiceAccount`. Two storages with different security needs therefore had to share a pod security context.

Each local `BackupStorage` now gets **its own accessor**, named `<backupstorage-name>-kubestash-netvol-accessor`, with its own `ServiceAccount` and RBAC. The pods carry invoker labels so that the accessors of different storages never select each other's pods:

```yaml
apiVersion: storage.kubestash.com/v1alpha1
kind: BackupStorage
metadata:
  name: team-a-storage
  namespace: demo
spec:
  storage:
    provider: local
    local:
      mountPath: /safe/data
      persistentVolumeClaim:
        claimName: team-a-backup-pvc
  runtimeSettings:
    pod:
      securityContext:
        fsGroup: 65534        # applies to this storage's accessor only
  usagePolicy:
    allowedNamespaces:
      from: Same
---
apiVersion: storage.kubestash.com/v1alpha1
kind: BackupStorage
metadata:
  name: team-b-storage
  namespace: demo
spec:
  storage:
    provider: local
    local:
      mountPath: /safe/data
      persistentVolumeClaim:
        claimName: team-b-backup-pvc
  runtimeSettings:
    pod:
      securityContext:
        fsGroup: 1000         # a different security context, no longer shared
  usagePolicy:
    allowedNamespaces:
      from: Same
```

```bash
$ kubectl -n demo get deploy
NAME                                       READY   UP-TO-DATE   AVAILABLE
team-a-storage-kubestash-netvol-accessor   1/1     1            1
team-b-storage-kubestash-netvol-accessor   1/1     1            1
```

Upgrades are handled for you. When a storage gets its own accessor, its volume is removed from the old shared `kubestash-netvol-accessor` Deployment. Once the last storage has moved out, the shared Deployment is scaled to zero and its `ServiceAccount` is removed, and the empty Deployment is garbage collected with the `BackupStorage` that owns it.

---

#### KubeDB Archivers: Retention Derived from the `RetentionPolicy`

This release also includes related changes in the KubeDB **PostgreSQL, MySQL and MariaDB** operators for continuous archiving (PITR). A restore always starts from a full backup, so WAL or binlog files older than the oldest full backup can never be used. Yet the archiver kept them for one year by default, even when your `RetentionPolicy` keeps full backups for only a few days.

When `spec.logBackup.retentionPeriod` is **not** set, the operator now derives it from the archiver's `RetentionPolicy`:

```
retentionPeriod = maxRetentionPeriod + longest gap between full backups   (rounded up to whole days)
```

The gap is added because KubeStash prunes snapshots only when a backup session runs, so the oldest snapshot can be up to one full-backup interval older than `maxRetentionPeriod`.

| Archiver / `RetentionPolicy` | `retentionPeriod` |
|---|---|
| `logBackup.retentionPeriod` is set | that value |
| `maxRetentionPeriod: 7d`, daily full backup | `8d` |
| `maxRetentionPeriod: 7d`, weekly full backup | `14d` |
| no `maxRetentionPeriod` (count-based only), or the policy or schedule cannot be read | `1y` (the old default), with a warning |

```yaml
apiVersion: storage.kubestash.com/v1alpha1
kind: RetentionPolicy
metadata:
  name: demo-retention
  namespace: demo
spec:
  maxRetentionPeriod: 7d        # full backups are kept for 7 days
  successfulSnapshots:
    last: 5
  failedSnapshots:
    last: 2
  usagePolicy:
    allowedNamespaces:
      from: All
---
apiVersion: archiver.kubedb.com/v1alpha1
kind: PostgresArchiver
metadata:
  name: pg-archiver
  namespace: demo
spec:
  databases:
    namespaces:
      from: Same
    selector:
      matchLabels:
        archiver: enabled
  fullBackup:
    driver: VolumeSnapshotter
    scheduler:
      schedule: "0 1 * * *"     # daily full backup, so WAL is kept for 8 days
  logBackup:
    runtimeSettings: {}         # retentionPeriod is not set, so it is derived: 7d + 1d = 8d
  retentionPolicy:
    name: demo-retention
    namespace: demo
  backupStorage:
    ref:
      name: s3-storage
      namespace: demo
    subDir: /pg-archive
  encryptionSecret:
    name: encrypt-secret
    namespace: demo
```

Setting `spec.logBackup.retentionPeriod` explicitly always wins. The result is less storage spent on log files you can never restore from.

---

### Improvements
- Removed the unused core `Endpoints` permission from the backup, restore and verify job `ClusterRole`s, giving the jobs slightly tighter privileges.
- Added the KubeVirt backup, restore and archiver guides to the [KubeStash docs](https://kubestash.com/docs/v2026.12.15/).
- All components are built with **Go 1.27** and **Kubernetes 1.37** libraries, on **debian:13** base images, with updated Go dependencies.

---

### Component Versions

The following components have been released as part of KubeStash v2026.12.15:

| Component | Version |
|-----------|---------|
| kubestash/apimachinery | [v0.33.0](https://github.com/kubestash/apimachinery/releases/tag/v0.33.0) |
| kubestash/kubestash | [v0.33.0](https://github.com/kubestash/kubestash/releases/tag/v0.33.0) |
| kubestash/cli | [v0.32.0](https://github.com/kubestash/cli/releases/tag/v0.32.0) |
| kubestash/kubedump | [v0.32.0](https://github.com/kubestash/kubedump/releases/tag/v0.32.0) |
| kubestash/pvc | [v0.32.0](https://github.com/kubestash/pvc/releases/tag/v0.32.0) |
| kubestash/workload | [v0.32.0](https://github.com/kubestash/workload/releases/tag/v0.32.0) |
| kubestash/manifest | [v0.25.0](https://github.com/kubestash/manifest/releases/tag/v0.25.0) |
| kubestash/volume-snapshotter | [v0.32.0](https://github.com/kubestash/volume-snapshotter/releases/tag/v0.32.0) |
| kubestash/vault | [v0.7.0](https://github.com/kubestash/vault/releases/tag/v0.7.0) |
| kubestash/ui-server | [v0.5.0](https://github.com/kubestash/ui-server/releases/tag/v0.5.0) |
| kubestash/installer | [v2026.12.15](https://github.com/kubestash/installer/releases/tag/v2026.12.15) |
| kubestash/docs | [v2026.12.15](https://github.com/kubestash/docs/releases/tag/v2026.12.15) |

---

## What Next?
Please try the latest release and give us your valuable feedback.

- If you want to install KubeStash in a clean cluster, please follow the installation instruction from [HERE](https://kubestash.com/docs/v2026.12.15/setup/install/kubestash/).
- If you want to upgrade KubeStash from a previous version, please follow the upgrade instruction from [HERE](https://kubestash.com/docs/v2026.12.15/setup/upgrade/).

### Support

To speak with us, please leave a message on [our website](https://appscode.com/contact/).

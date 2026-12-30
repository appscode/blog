---
title: Announcing KubeDB v2026.12.15
date: "2026-12-15"
weight: 15
authors:
- Saurov Chandra Biswas
tags:
- archiver
- backup
- branching
- clickhouse
- cloud-native
- database
- disaster-recovery
- documentdb
- druid
- elasticsearch
- kafka
- kubedb
- kubernetes
- mariadb
- milvus
- mongodb
- mysql
- opensearch
- oracle
- percona-xtradb
- pgbouncer
- pitr
- postgres
- qdrant
- rabbitmq
- redis
- singlestore
- valkey
---

KubeDB **v2026.12.15** brings **Disaster Recovery across two data centers (DC-DR)** to Postgres, MySQL, MariaDB, Elasticsearch, OpenSearch, RabbitMQ and ClickHouse: one database spans two Kubernetes clusters and fails over between them automatically.

This release also adds **PostgreSQL 19**, extends **KubeDB Branching** to Oracle and ClickHouse, adds **volume snapshot backup for Qdrant**, and ships new versions of many databases. Several older **Redis and Valkey** versions are now deprecated, so check the [upgrade notes](#redis-and-valkey) before you upgrade.

---

## Key Highlights

* **DC-DR** — automatic failover and planned switchover across two data centers for Postgres, MySQL, MariaDB, Elasticsearch, OpenSearch, RabbitMQ and ClickHouse
* **PostgreSQL 19** — `19.0` and `19.0-bookworm`, with HA, PITR and logical backup
* **Branching for Oracle and ClickHouse** — independent copies of your database for testing and development
* **Qdrant Volume Snapshot Backup** — back up Qdrant with CSI volume snapshots through KubeStash
* **Log Retention from RetentionPolicy** — archivers derive the log retention period when you don't set one
* **New versions** — Milvus `3.0.7` (CPU and GPU), DocumentDB `pg17-1.2.0`, ClickHouse `26.8.57`, Kafka `4.4.0`, MariaDB `13.1.2`, RabbitMQ `4.4.1` and more
* **Redis/Valkey** — new patch releases, and older patch releases are deprecated

---

## KubeDB Branching

[KubeDB Branching](https://kubedb.com/docs/v2026.12.15/operatormanual/branching/) now supports **Oracle and ClickHouse**, in addition to the databases supported earlier. A branch is an independent copy of your database that you can use for testing and development without affecting the source.

**Prerequisite:** The source storage class must support CSI snapshots.

The following is an example for ClickHouse:

```yaml
apiVersion: courier.kubedb.com/v1alpha1
kind: Branch
metadata:
  name: prod-ch-dev
  namespace: demo
spec:
  source:
    databaseRef:
      apiGroup: kubedb.com
      kind: ClickHouse
      name: prod-ch
    namespace: demo
  target:
    namespace: demo
    name: prod-ch-dev
    storageClassName: ceph-rbd
  deletionPolicy: Delete
```

---

## Disaster Recovery Across Two Data Centers (DC-DR)

KubeDB can now run one database across **two data centers**, with automatic failover between them.

- **Topology:** two spoke clusters hold the data. A hub cluster runs the operators and a data-less arbiter. The clusters are connected with KubeSlice and [Open Cluster Management](https://open-cluster-management.io/).
- **FailoverGroup:** each database gets its own failover scope. Several databases can share one group, and then they always fail over together.
- **Automatic failover:** if the active data center is lost, the other one takes over.
- **Planned switchover:** set the `dr.kubedb.com/switchover-to` annotation to move the database to the other data center.
- **DR status:** `status.disasterRecovery` reports the phase, the active data center and whether the database is protected.

DC-DR is off by default. Enable it when you install KubeDB:

```yaml
petset:
  features:
    ocm:
      enabled: true      # place DC-DR pods on the spokes through OCM ManifestWorks
kubedb-provisioner:
  dcDR:
    enabled: true        # run the DC-DR failover orchestrator
    localDC: hub         # the hub's own OCM ManagedCluster name
```

See the [install guide](https://kubedb.com/docs/v2026.12.15/guides/postgres/distributed/install/) for the complete setup, including `dr-controlplane`.

### PostgreSQL

A `FailoverGroup` and a `PlacementPolicy` describe where the pods run. The database opts in with the `dr.kubedb.com/enabled` annotation:

```yaml
apiVersion: apps.k8s.appscode.com/v1
kind: FailoverGroup
metadata:
  name: pg-dr
spec: {}
---
apiVersion: apps.k8s.appscode.com/v1
kind: PlacementPolicy
metadata:
  name: pg-dr
spec:
  clusterSpreadConstraint:
    distributionRules:
    - {clusterName: spoke-1, replicaIndices: [0, 1], role: Member}
    - {clusterName: spoke-2, replicaIndices: [2, 3], role: Member}
    - {clusterName: hub, replicaIndices: [], role: Arbiter}
    failoverPolicy:
      mode: TwoDC
      failoverGroupRef: {name: pg-dr}
    slice:
      projectNamespace: kubeslice-demo
      sliceName: demo-slice
---
apiVersion: kubedb.com/v1
kind: Postgres
metadata:
  name: pg-dr
  namespace: demo
  annotations:
    dr.kubedb.com/enabled: "true"
spec:
  version: "17.9"
  distributed: true
  replicas: 4
  storage:
    accessModes: [ReadWriteOnce]
    resources: {requests: {storage: 20Gi}}
  podTemplate:
    spec:
      podPlacementPolicy: {name: pg-dr}
  deletionPolicy: WipeOut
```

To switch over to the other data center:

```bash
kubectl annotate postgres -n demo pg-dr dr.kubedb.com/switchover-to=spoke-2
```

- **Safety controls:** `standby-hold` keeps a data center from taking over, and a break-glass override pins the active data center.
- **Day-2 operations:** Restart, Reconfigure, ReconfigureTLS, RotateAuth, VerticalScaling (`Restart` mode only), VolumeExpansion (`Online` mode only), HorizontalScaling (per data center) and UpdateVersion are supported. A major version update has guided manual steps. StorageMigration is refused.
- **Backup and restore:** full backups run in the active data center, WAL archiving continues across a failover, PITR restores into a new DC-DR database, and logical backup and restore work.
- **Stretched hub:** optionally, run a highly available hub spread across sites.

Replication between data centers is asynchronous, so losing the active data center can lose writes that were not yet streamed. Read replicas are not supported on a DC-DR database. Read the [DC-DR guide](https://kubedb.com/docs/v2026.12.15/guides/postgres/distributed/overview/) before you set it up.

### Other Databases

MySQL, MariaDB, Elasticsearch, OpenSearch, RabbitMQ and ClickHouse use the same `FailoverGroup` and `PlacementPolicy` objects. Adjust the replica indices to the number of replicas: `[0, 1, 2]` and `[3, 4, 5]` for six replicas, `[0, 1]` and `[2, 3]` for four. Then point the database at the policy and switch over with the same annotation.

#### MySQL

Each data center runs its own single-primary Group Replication group with a full copy of the data. Replication to the standby is asynchronous, so losing the active data center abruptly can lose the most recent transactions. A coordinator sidecar keeps the standby read-only. A returning data center with diverged data can be re-seeded; automatic re-seed is opt-in (`DC_DR_AUTO_RESEED`).

```yaml
apiVersion: kubedb.com/v1
kind: MySQL
metadata:
  name: my-dr
  namespace: demo
  annotations:
    dr.kubedb.com/enabled: "true"
spec:
  version: "8.4.8"
  distributed: true
  replicas: 6
  topology:
    mode: GroupReplication
    group:
      mode: Single-Primary
  storage:
    accessModes: [ReadWriteOnce]
    resources: {requests: {storage: 1Gi}}
  podTemplate:
    spec:
      podPlacementPolicy: {name: my-dr}
  deletionPolicy: WipeOut
```

#### MariaDB

Each data center runs its own Galera cluster with a full copy of the data. A data center has 1 node or an odd number of 3 to 9, and at least one of them needs 3 or more. Replication, fencing and re-seed work as for MySQL.

```yaml
apiVersion: kubedb.com/v1
kind: MariaDB
metadata:
  name: md-dr
  namespace: demo
  annotations:
    dr.kubedb.com/enabled: "true"
spec:
  version: "11.8.5"
  distributed: true
  replicas: 6
  topology:
    mode: GaleraCluster
  storage:
    accessModes: [ReadWriteOnce]
    resources: {requests: {storage: 1Gi}}
  podTemplate:
    spec:
      podPlacementPolicy: {name: md-dr}
  deletionPolicy: WipeOut
```

#### Elasticsearch and OpenSearch

The active data center is copied to the standby with cross-cluster replication: CCR for Elasticsearch, which needs a license that includes CCR, and the replication plugin for OpenSearch. New indices are followed automatically, and a coordinator sidecar keeps the standby write-blocked. Combined and dedicated-role clusters are supported. A planned switchover drains to the exact checkpoints before the move, and a returning data center is reseeded automatically when no unique data can be lost.

```yaml
apiVersion: kubedb.com/v1
kind: Elasticsearch
metadata:
  name: es-dr
  namespace: demo
  annotations:
    dr.kubedb.com/enabled: "true"
spec:
  version: xpack-9.5.3 # opensearch-3.10.1 for OpenSearch
  distributed: true
  enableSSL: true
  replicas: 6
  storage:
    accessModes: [ReadWriteOnce]
    resources: {requests: {storage: 1Gi}}
  podTemplate:
    spec:
      podPlacementPolicy: {name: es-dr}
  deletionPolicy: WipeOut
```

#### RabbitMQ

Each data center runs its own RabbitMQ cluster. The active one copies the messages of every replicated exchange to the standby through outbox queues and shovels, and keeps exchanges, queues, bindings and users in sync. Use quorum queues. The standby refuses publishes. A returning data center that holds messages of its own is reseeded only after you approve it with `dr.kubedb.com/reseed=<data center>`.

```yaml
apiVersion: kubedb.com/v1alpha2
kind: RabbitMQ
metadata:
  name: rmq-dr
  namespace: demo
  annotations:
    dr.kubedb.com/enabled: "true"
spec:
  version: "4.2.9"
  distributed: true
  replicas: 6
  storage:
    accessModes: [ReadWriteOnce]
    resources: {requests: {storage: 1Gi}}
  podTemplate:
    spec:
      podPlacementPolicy: {name: rmq-dr}
  deletionPolicy: WipeOut
```

#### ClickHouse

Every shard has replicas in both data centers. An operator-managed ClickHouse Keeper (3 or 5 pods per data center) votes in the active data center, and the standby follows it as a learner. A switchover moves the Keeper quorum. DC-DR needs durable storage, authentication and at least 2 replicas per shard.

```yaml
apiVersion: kubedb.com/v1alpha2
kind: ClickHouse
metadata:
  name: ch-dr
  namespace: demo
  annotations:
    dr.kubedb.com/enabled: "true"
spec:
  version: "25.12.3"
  distributed: true
  clusterTopology:
    clickHouseKeeper:
      externallyManaged: false
      spec:
        replicas: 3
        storageType: Durable
        storage:
          accessModes: [ReadWriteOnce]
          resources: {requests: {storage: 1Gi}}
    cluster:
      name: dcdr
      shards: 1
      replicas: 4
      storageType: Durable
      storage:
        accessModes: [ReadWriteOnce]
        resources: {requests: {storage: 2Gi}}
      podTemplate:
        spec:
          podPlacementPolicy: {name: ch-dr}
  deletionPolicy: WipeOut
```

---

## Postgres

### PostgreSQL 19

This release adds PostgreSQL `19.0` in two variants: `19.0` (Alpine) and `19.0-bookworm` (Debian). Both support standalone and high-availability deployments, continuous archiving with point-in-time recovery, and logical backup through the KubeStash Postgres addon (`postgres-addon`).

```yaml
apiVersion: kubedb.com/v1
kind: Postgres
metadata:
  name: pg-19
  namespace: demo
spec:
  version: "19.0"
  replicas: 3
  storage:
    storageClassName: standard
    accessModes: [ReadWriteOnce]
    resources: {requests: {storage: 1Gi}}
  deletionPolicy: WipeOut
```

### Other Improvements

- **Safer version upgrades:** an `UpdateVersion` ops request is rejected if the target image drops an extension bundled with the current one.
- **Monitoring:** the exporter's `stat_checkpointer` collector is enabled for PostgreSQL 17 and later.

---

## Log Retention for Archivers

If you leave `logBackup.retentionPeriod` unset on an archiver, KubeDB now derives it from the archiver's `RetentionPolicy`: its `maxRetentionPeriod` plus one full backup interval, rounded up to whole days. If that cannot be computed, for example when the policy keeps snapshots only by count, logs are kept for one year.

---

## Milvus

This release adds Milvus `3.0.7` in two variants: `3.0.7`, the standard CPU image, and `3.0.7-gpu`, for GPU-accelerated vector indexes and search. Both support continuous archiving with the KubeStash Milvus addon (`milvus-addon`).

Upgrade an existing Milvus `3.0.0` database with a `MilvusOpsRequest`:

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: MilvusOpsRequest
metadata:
  name: milvus-update-version
  namespace: demo
spec:
  type: UpdateVersion
  databaseRef:
    name: milvus-cluster
  updateVersion:
    targetVersion: 3.0.7
```

To deploy a new GPU-enabled Milvus, set `spec.version: 3.0.7-gpu`.

---

## DocumentDB

This release adds DocumentDB `pg17-1.2.0` (DocumentDB `1.2.0` on PostgreSQL 17). It uses the new `documentdb-init:0.2.0` init container, which DocumentDB 1.2 requires. It supports standalone and high-availability deployments, TLS, automatic failover, and backup with point-in-time recovery through `documentdb-addon`.

```yaml
apiVersion: kubedb.com/v1alpha2
kind: DocumentDB
metadata:
  name: documentdb-demo
  namespace: demo
spec:
  version: pg17-1.2.0
  replicas: 3
  storage:
    storageClassName: standard
    accessModes:
      - ReadWriteOnce
    resources:
      requests:
        storage: 1Gi
  deletionPolicy: WipeOut
```

---

## ClickHouse

This release adds ClickHouse `26.8.57`, with shards and replicas, ClickHouse Keeper, TLS, and continuous archiving with point-in-time recovery through `ClickHouseArchiver`. Upgrade an existing database with a `ClickHouseOpsRequest` of type `UpdateVersion`.

```yaml
apiVersion: kubedb.com/v1alpha2
kind: ClickHouse
metadata:
  name: clickhouse-demo
  namespace: demo
spec:
  version: 26.8.57
  clusterTopology:
    cluster:
      name: appscode-cluster
      shards: 2
      replicas: 2
      storageType: Durable
      storage:
        storageClassName: standard
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 1Gi
  deletionPolicy: WipeOut
```

---

## Qdrant

### Volume Snapshot Backup and Restore

Qdrant can now be backed up with CSI volume snapshots, using the `volume-snapshot` task of `qdrant-addon`:

```yaml
addon:
  name: qdrant-addon
  tasks:
    - name: volume-snapshot
      params:
        volumeSnapshotClassName: longhorn-snapshot-vsc
```

See the [Qdrant volume snapshot guide](https://kubedb.com/docs/v2026.12.15/guides/qdrant/backup/volume-snapshot/) for the complete backup and restore steps. This release also adds Qdrant `1.18.3`, `1.19.2` and `1.20.3`.

---

## MariaDB

- **MaxScale service template:** `spec.serviceTemplates` accepts the new `maxscale` alias, which configures the MaxScale Service in Replication mode. Without it, that Service uses the `primary` template.
- **PITR:** restores now work when the archiver repository is in another namespace.
- **New version:** MariaDB `13.1.2`.

---

## MySQL

- **PITR:** restores now work when the archiver repository is in another namespace.

---

## MSSQLServer

- The log backup archiver now picks up the new password after `RotateAuth`.

---

## Kafka

- External access now works on Kafka 3.x, and the primary and broker service templates can be set independently.
- **New version:** Kafka `4.4.0`.

---

## PgBouncer

- **New version:** PgBouncer `1.26.2`.
- **Monitoring over TLS:** all active PgBouncer versions now use `pgbouncer_exporter` `v0.1.2`, which can connect to PgBouncer over TLS.

---

## Redis and Valkey

| Line | Added | Deprecated |
|---|---|---|
| Redis 6.2 | `6.2.24` | `6.2.14`, `6.2.16` |
| Redis 7.0 | - | `7.0.14` |
| Redis 7.2 | `7.2.17` | `7.2.3`, `7.2.6` |
| Redis 7.4 | `7.4.12` | `7.4.0`, `7.4.1`, `7.4.6` |
| Redis 8.2 | `8.2.13` | `8.2.2` |
| Valkey 7.2 | `valkey-7.2.17` | `valkey-7.2.5`, `valkey-7.2.9` |
| Valkey 8.0 | `valkey-8.0.14` | `valkey-8.0.3` |
| Valkey 8.1 | `valkey-8.1.13` | `valkey-8.1.1` |

Redis `4.0.11`, `5.0.14`, `6.0.20`, `7.0.15`, `7.2.4` and `8.0.4` remain active.

**Before you upgrade:** the operator skips reconciling a database whose version is marked deprecated, and a deprecated version can't be the target of an `UpdateVersion` ops request. By default, the catalog chart does not install deprecated versions. It keeps a version active if the version is in use (listed in the chart's `versionConfigMap` ConfigMap) or set in `enableVersions`:

```yaml
enableVersions:
  Redis:
  - 7.4.6
```

Use this only as a temporary step, and move to a new version with an `UpdateVersion` ops request.

| From | Up to |
|---|---|
| `6.0.20`, `6.2.14` | `6.2.24` |
| `6.2.16`, `6.2.24` | `7.0.15` |
| `7.0.x`, `7.2.x` | `7.4.12` |
| `7.4.0`, `7.4.1` | `7.4.12` |
| `7.4.6`, `7.4.12`, `8.0.4`, `8.2.2` | `8.2.13` |
| Older Valkey patches | The latest patch of the same line |

```yaml
apiVersion: ops.kubedb.com/v1alpha1
kind: RedisOpsRequest
metadata:
  name: redis-update-version
  namespace: demo
spec:
  type: UpdateVersion
  databaseRef:
    name: sample-redis
  updateVersion:
    targetVersion: 7.4.12
```

---

## New Database Versions

| Database | Versions |
|---|---|
| ClickHouse | `26.8.57` |
| DocumentDB | `pg17-1.2.0` |
| Druid | `39.0.0` |
| Elasticsearch / OpenSearch | `xpack-8.19.26`, `opensearch-3.10.1` |
| Kafka | `4.4.0` |
| MariaDB | `13.1.2` |
| Milvus | `3.0.7`, `3.0.7-gpu` |
| MongoDB | `7.0.48`, `8.0.38`, `8.3.17`, `9.0.8`, `percona-7.0.48`, `percona-8.0.38`, `percona-8.3.17` |
| Percona XtraDB | `9.7.2` |
| PgBouncer | `1.26.2` |
| Postgres | `19.0`, `19.0-bookworm` |
| Qdrant | `1.18.3`, `1.19.2`, `1.20.3` |
| RabbitMQ | `4.2.9`, `4.3.8`, `4.4.1` |
| Redis | `6.2.24`, `7.2.17`, `7.4.12`, `8.2.13` |
| SingleStore | `9.0.49` |
| Valkey | `valkey-7.2.17`, `valkey-8.0.14`, `valkey-8.1.13` |

---

## Support

- **Contact Us**: Reach out via [our website](https://appscode.com/contact/).
- **Release Updates**: Join our [google group](https://groups.google.com/a/appscode.com/g/releases) for release updates.
- **Stay Updated**: Follow us on [Twitter/X](https://x.com/KubeDB) for product announcements.
- **Tutorials**: Subscribe to our [YouTube channel](https://youtube.com/@appscode) for tutorials on production-grade Kubernetes tools.
- **Learn More**: Explore [Production-Grade Databases in Kubernetes](https://kubedb.com/).
- **Report Issues**: File bugs or feature requests on [GitHub](https://github.com/kubedb/project/issues/new).

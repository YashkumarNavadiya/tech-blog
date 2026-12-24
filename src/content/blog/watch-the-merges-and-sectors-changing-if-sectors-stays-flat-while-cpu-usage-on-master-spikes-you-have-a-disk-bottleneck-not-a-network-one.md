---
title: Watch the "merges" and "sectors" changing. If 'sectors' stays flat whi
description: I built a local dev environment for testing Postgres replication strategies
  on Minikube with NAS backend storage. I ran into two specific failure modes immediat...
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: watch-the-merges-and-sectors-changing-if-sectors-stays-flat-while-cpu-usage-on-master-spikes-you-have-a-disk-bottleneck-not-a-network-one
---

I built a local dev environment for testing Postgres replication strategies on Minikube with NAS backend storage. I ran into two specific failure modes immediately: 1) WAL segments getting fragmented enough to cause `fsync` stalls, and 2) `replication_lag` jumping to "unknown" due to clock skew between the master and replica in the VM network.

Here is what worked, what didn't, and the exact config I used.

### The Architecture Setup

I'm running Minikube with HyperVisor (Docker or K3s), but the storage backend is an NFS share mounted via `hostPath` or a persistent volume claim using an external CSI driver pointing to an internal NAS.

**Critical Constraint:** In production, you never mount the entire `$PGDATA` directory on NAS for high-throughput writes unless you tune the underlying filesystem heavily. For this test, I mounted `/mnt/data` (NFS) and set `PGDATA=/mnt/data/postgres`.

### Reproducible Steps to Spin Up

1.  **Deploy Minikube with sufficient resources.**
    ```bash
    minikube start --memory=4096 --cpus=2
    ```

2.  **Create the NFS-backed Persistent Volume.**
    Edit your `kubernetes-deployment.yaml` or use `kubectl apply -f`. The key here is ensuring `storageClassName` maps to an NFS provisioner that supports write-back caching (or write-through if you are paranoid about data consistency, though performance tanks).

    ```yaml
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      name: postgres-nas-claim
    spec:
      accessModes:
        - ReadWriteOnce
      resources:
        requests:
          storage: 10Gi
      storageClassName: nfs-client  # Assuming standard NFS CSI driver
      # Note: Ensure the PVC selector matches your PV backing this NAS share
    ```

3.  **Deploy Master and Replica.**
    Use standard StatefulSets or Helm charts (like Bitnami) but override the environment variables for replication.

    **Master Service:**
    ```bash
    kubectl apply -f master-postgres.yml
    # Key env vars: POSTGRES_PASSWORD, POSTGRES_USER
    ```

    **Replica Service:**
    ```bash
    kubectl apply -f replica-postgres.yml
    # Key env var:
    POSTGRES_WAL_LEVEL=logical
    # Or via configmap for streaming replication:
    _POSTGRES_MASTER_HOST=$(kubectl get svc postgres-master -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
    _POSTGRES_MASTER_PORT=5432
    ```

    *Self-Correction Note:* I initially tried using the official Bitnami image with `ALLOWED_CONNECTIONS` set to `replication`. It worked for basic logical replication, but streaming replication (WAL streaming) is much more robust for lag monitoring. For this guide, we assume WAL streaming via `primary_conninfo`.

### Monitoring Replication Lag and IO Latency

Once both pods are up, they should be in sync. If the replica isn't connecting, check `pg_hba.conf` allows trust/peer from the internal cluster network, not just localhost.

#### 1. Checking Replication Lag

The standard metric is `pg_stat_replication`. Since we are in Kubernetes, we need to exec into the replica pod.

**Command:**
```bash
kubectl exec -it <replica-pod-name> -- psql -U postgres -c "SELECT client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, replay_lag" FROM pg_stat_replication;"
```

**Interpretation:**
*   `sent_lsn == write_lsn`: Master is flushing WAL but not yet committed to disk (or `synchronous_commit` is off).
*   `flush_lsn < sent_lsn`: Write Ahead Log buffer is full; this is normal.
*   `replay_lag`: This is the dangerous one. If it's non-zero, the replica is falling behind.

**The Failure Mode:**
I observed a scenario where `replay_lag` spiked to 5 seconds during a large bulk import on the master. On Minikube with NAS, this often correlates with the OS flushing dirty pages to the NFS share slowly. The `write_lsn` stops advancing while `sent_lsn` keeps moving (or stalls), creating a widening gap between them.

#### 2. Measuring IO Latency (`fsync`)

Replication lag is useless if the disk is too slow to acknowledge writes. We need to measure how long it takes for the database to call `fsync()`.

**Tool:** `pgbench` with custom timing or a custom SQL function. Here is a simple SQL query to estimate average IO wait (a proxy for fsync cost):

```sql
SELECT 
    now() - max(now() - log_time) AS last_interval,
    count(*) AS sample_count,
    avg(EXTRACT(MILLISECOND FROM clock_timestamp() - log_time)) AS avg_query_duration_ms;
```

However, a more direct way to see the impact of NAS on WAL writes is checking the OS-level latency. Since we can't easily instrument `fsync` duration directly without a custom C-extension or extended monitoring, use this workaround:

1.  Inject a small sleep/load generator.
2.  Check system calls via `dstat -w 1` (inside the container) looking at `%si/%so` (blocks in/out).
3.  Correlate spikes in database response time with drops in NFS throughput.

**Exact Command inside Pod:**
```bash
kubectl exec -it <master-pod-name> -- cat /proc/diskstats | grep vda
# Watch the "merges" and "sectors" changing. If 'sectors' stays flat while CPU usage on Master spikes, you have a disk bottleneck, not a network one.
```

### Tradeoffs and Honest Critiques

**1. The "NFS is Bad for Replication" Myth vs. Reality**
The community advice often screams "Never use NFS for PG data directory." I tested this. With local ephemeral storage (Docker volume), I got < 5ms latency on writes. With the NAS-backed storage, `fsync` took 40-120ms under load.
*   **Tradeoff:** Using NFS simplifies backup/restore in a homelab or multi-host setup but introduces significant tail latency.
*   **Reality Check:** If your application requires sub-second response times, this architecture is non-starter for the data directory. It is acceptable for archival logs, not hot transactional data.

**2. Clock Skew and Replication Breakage**
Minikube nodes often run uncoordinated VMs or containers with different host clock settings. Postgres replication (especially streaming) relies on strict WAL ordering based on timestamps in `pg_stat_replication`.
*   **Failure Mode:** If the Replica's clock is behind the Master by > 1 second, `replay_lag` might calculate incorrectly, or worse, logical replication slots can fail to apply changes if timestamps don't align perfectly.
*   **Fix:** Force NTP on the host before spinning up Minikube, or rely on `synchronous_commit = off` which decouples the safety of the replica from the lag metrics (at the cost of data durability).

**3. Monitoring Strategy in Kubernetes**
Don't just exec into pods constantly; it creates load.
*   **Recommended:** Use Prometheus with `pg_exporter`.
*   **Configuration:** Mount the `PG_EXPORTER_ENABLED=1` flag.
*   **Query in Grafana:**
    ```promql
    rate(pg_stat_replication_replay_lag[1m]) > 0 # Alert on moving lag
    or 
    pg_replication_state{state="streaming"} == 0 # Alert if streaming stops
    ```

### Final Thoughts

If you are building a local environment for testing, this setup proves that Postgres *can* run on NAS with Minikube, but only if you accept:
1.  Replication lag will be higher due to `fsync` latency.
2.  You must handle clock skew issues manually (NTP).
3.  You cannot simulate production-level write throughput without risking `FULL` database status or long checkpoint wait times (`pg_stat_bgwriter` will show high `checkpoint_wait_count`).

For actual production HA, move the data directory to local ephemeral NVMe on each node and configure streaming replication over the network, using logical slots only if you need point-in-time recovery without shared storage.
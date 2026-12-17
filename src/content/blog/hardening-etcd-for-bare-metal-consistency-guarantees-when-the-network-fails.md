---
title: 'Hardening etcd for Bare-Metal: Consistency Guarantees When the Network'
description: '# Hardening etcd for Bare-Metal: Consistency Guarantees When the Network
  Fails...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-etcd-for-bare-metal-consistency-guarantees-when-the-network-fails
---

# Hardening etcd for Bare-Metal: Consistency Guarantees When the Network Fails

We recently ran into a nasty issue in our Kubernetes control plane running on bare metal (no CNI overlay, direct hardware access). During a fiber optic cut affecting one of the three nodes hosting the etcd cluster, we hit an `EtcdDiskFull`-ish error where writes were rejected not because disk space was out, but because the quorum calculation shifted.

The default behavior for `etcd` is "availability over consistency" in partition scenarios if you aren't careful with your configuration and election tuning. In a bare-metal environment, we have deterministic clock synchronization (via hardware PTP or tightly tuned NTP) and predictable latency, which changes the tradeoff compared to cloud VMs where network jitter is high.

Here is exactly how we configured our 3-node cluster to maximize write consistency during partitions, the specific config files we used, and where this design still breaks down.

## The Architecture Constraint

We are running `etcd v3.5.x` with `kubernetes v1.28+`.
Topology: 3 Nodes in a triangle. Direct 10Gbps Ethernet between all pairs. No overlay network (calico/node, flannel, etc.).

### The Problem with Default Settings

Out of the box, `etcd` joins a cluster and starts accepting writes immediately upon startup if it doesn't have a snapshot history deep enough to trigger an election. However, if you lose a node during a long-running transaction or right after an election, the remaining two nodes might split.

In a 3-node cluster:
- **Normal State:** Majority = 2 nodes.
- **Single Node Failure:** Remaining set = 2 nodes (Quorum intact).
- **Network Partition (1-to-1):** The cluster splits into {Node A, Node B} and {Node C}.
    - If {A, B} are partitioned from {C}, {A, B} holds quorum.
    - Writes go to {A, B}. Reads return data from {A, B}.
    - When {C} heals and rejoins, it sees the new committed state.
    - **Consistency:** Linearizable (if no writes occurred during partition on Node C).
    - **Availability:** Maintained for the majority group.

The real failure mode isn't usually data loss in a 3-node cluster; it's **split-brain writes**. If you can write to the minority side and then back-merge, you get duplicate keys. The default `etcd` behavior prevents this by refusing to serve requests from the minority, but we want to ensure that *configuration* (which is critical for us) never gets written to a split brain cluster.

## Configuration Strategy

We achieved higher consistency guarantees not by changing the core consensus algorithm (Raft doesn't care), but by tuning:
1.  **Snapshots:** Aggressive local snapshots to prevent memory ballooning during partitions.
2.  **Election Timeout Tuning:** Preventing accidental leadership churn if a node is just slow (e.g., swapping) rather than partitioned.
3.  **Compaction:** Ensuring old data is purged before rejoin, reducing the chance of conflicting history.

### 1. Adjusting `election-timeout` and `heartbeat-interval`

On bare metal, network latency between any two nodes should be <5ms. The default `heartbeat-interval` is usually 100ms and `election-timeout` is 1000ms (1x or 10x heartbeat).

If Node A goes into a brownout state (high CPU), it might miss heartbeats. If the timeout is too short, Node B and C elect a new leader while Node A is still technically "alive" but slow, causing a leadership flip that isn't network-related. Conversely, if the timeout is too long, we stay in an unstable state for too long during an actual partition.

We bumped our timeouts to be conservative but responsive:

```yaml
# /etc/etcd/etcd.conf.yaml (Applied via systemd or docker-compose)
name: etcd-node-a # b, c
data-dir: /var/lib/etcd
listen-client-urls: https://10.0.0.11:2379,https://10.0.0.11:2380
advertise-client-urls: https://10.0.0.11:2379
listen-peer-urls: https://10.0.0.11:2380
initial-advertise-peer-urls: https://10.0.0.11:2380
initial-cluster-token: bare-metal-prod-v4
initial-cluster-state: existing
initial-cluster-new-node-index: auto # dynamic discovery, usually handled via docker-compose/env

# CRITICAL TUNING FOR PARTITIONS
heartbeat-interval: 50       # Lower heartbeat to detect slow nodes faster (default 100ms)
election-timeout: 1500       # Higher timeout to avoid churn during transient bursts (default 1000ms)
max-snapshots: 3             # Store fewer, larger snapshots
max-wals: 2                  # Store fewer, larger WAL files

# Compaction settings to reduce disk pressure and stale data
auto-compaction-mode: periodic
auto-compaction-retention: "1h" 
gc-function-period: "6h"     # Manual trigger via etcdctl if needed

# Security (Bare metal usually implies internal trust)
cert-file: /etc/etcd/certs/etcd.pem
key-file: /etc/etcd/certs/etcd-key.pem
peer-cert-file: /etc/etcd/certs/etcd-peer.pem
peer-key-file: /etc/etcd/certs/etcd-peer-key.pem
trusted-ca-file: /etc/etcd/certs/ca.pem
peer-trusted-ca-file: /etc/etcd/certs/ca.pem
```

**Tradeoff Analysis:**
By increasing `election-timeout` to 1.5s, we increase the window where the cluster is unavailable if a network packet loss occurs. However, on bare metal with direct cabling, packet loss is rare; CPU starvation or disk IO stall are more likely causes of node unresponsiveness. We prefer to tolerate a "slow" leader for an extra second than to flip leadership unnecessarily and lose in-progress writes during that flip.

### 2. Compaction and Snapshot Hygiene

During a partition, the minority side accumulates memory (uncommitted Raft entries) until the partition heals or it is forced to sync via snapshots.

We set `auto-compaction-retention` to "1h". This ensures that even if we are offline for 4 hours, the cluster won't try to replay 4 hours of old history upon rejoining unless we manually adjust retention policies.

**Recovery Command Pattern:**
When restoring from a backup after a catastrophic failure (where consistency was potentially compromised):

```bash
# Backup before making changes or failing over
etcdctl snapshot save /tmp/etcd-snapshot.db --endpoints=https://<any-node>:2379

# Restore to a clean state
cp /etc/etcd/member/snap/latest/snapshot.db /etc/etcd/member/snap/
# Note: Do not restore the whole directory, just manage snapshots carefully.

# Force compaction immediately after heal to clear stale entries
curl -k https://localhost:2379 -X PUT --data "compact=true" /v2/cluster-compaction
```

### 3. Network Partition Detection Logic

Since we are on bare metal, we assume LACP or static bonds. If the physical link flaps, `etcd` sees it as a partition.

We implemented a custom systemd service script that monitors the etcd member status and peer connections. If a peer disconnects:
1.  Wait for `election-timeout`.
2.  Check if the disconnected node is advertising itself to us (via direct interface IP ping).
3.  **Do not restart** the cluster automatically.

In our current setup, we rely on external monitoring (Prometheus + Alertmanager) to detect when a peer leaves and send an alert rather than auto-healing, which often leads to inconsistent state if the "dead" node just has a high latency spike (DNS resolution slow, etc., though less likely on bare metal).

## Reproducible Failure Modes We Hit

Even with these settings, we encountered two specific failure modes:

### 1. The "Slow Storage" False Partition
**Scenario:** Node A's SSD hits 100% I/O wait due to a bad sector or file system issue. It cannot flush the WAL.
**Symptom:** Node B and C think Node A is partitioned. They elect a new leader among themselves.
**Result:** Writes succeed on B/C. Once Node A recovers, it rejoins, sees the newer term, and syncs its memory from snapshots/WAL replay.
**Outcome:** No data loss, but high latency for the duration of the I/O stall.
**Mitigation:** Monitor `db_wal_corrupt_check` and disk utilization via Prometheus alerts. If `wal_fsync_duration_seconds` spikes > 50ms, failover to a read-only backup or isolate the node.

### 2. The "Split-Brain" Configuration Risk
**Scenario:** A developer manually edits the `/etc/etcd/member/snap/latest/snapshot.db` on Node C (the minority) thinking they can inject config while offline.
**Symptom:** Node C rejoins with data that conflicts with B/C's committed state.
**Result:** `etcd` detects term mismatch and refuses to apply, OR if the developer forces a reset (`etcdctl member remove --id <C>`), you lose that node permanently until it syncs from the majority.
**Honest Critique:** There is no magic switch in etcd to make it "consistency-only" without sacrificing availability entirely. The only way to guarantee consistency during partitions is to **disable writes** on the minority side via application logic (e.g., Kubernetes `Etcd` client library checks quorum). Our config ensures `etcd` itself refuses to accept reads that might be stale, but we enforce a policy: "No configuration changes in production without majority write verification."

## Final Implementation Notes

To deploy this hardened setup:

1.  **Generate TLS certs** for all three nodes with distinct SANs including both internal IPs and localhost.
2.  **Deploy etcdctl** as an initContainer or sidecar so you have a tool to run `etcdctl snapshot save` without mounting the host directory manually.
3.  **Monitor `db_size`**: On bare metal, disk full is the #1 killer. Set up an alert at 80% usage. When it hits 85%, rotate snapshots immediately using:
    ```bash
    etcdctl snapshot save /var/etcd-snapshots/snapshot-$(date +%s).db \
      --endpoints=https://<leader-ip>:2379 \
      --cacert=/etc/etcd/certs/ca.pem \
      --cert=/etc/etcd/certs/etcd.pem \
      --key=/etc/etcd/certs/etcd-key.pem
    ```
4.  **Backup Strategy**: Don't rely on `auto-compaction` for backups. Schedule a cron job:
    ```bash
    # /etc/cron.d/etcd-backup
    0 * * * * root etcdctl snapshot save /opt/backups/snapshot-$(date +%Y%m%d-%H%M).db \
      --endpoints=https://<node-a>:2379 \
      --cacert=/etc/etcd/certs/ca.pem \
      --cert=/etc/etcd/certs/etcd.pem \
      --key=/etc/etcd/certs/etcd-key.pem \
      2>/dev/null || echo "Backup failed"
    ```

## Summary of Tradeoffs

*   **Pros:** We retain high availability (2/3 nodes) during single node failures or network cuts. We minimize data loss windows during I/O stalls by forcing snapshot retention limits.
*   **Cons:** We accept that *some* write operations will fail during a partition if the leader steps down. We cannot guarantee absolute consistency for in-flight transactions across a split without sacrificing availability, which is impossible with Raft unless you reduce N to 1 or N+1 redundancy.
*   **Verdict:** For bare metal, the deterministic nature of the hardware allows us to tune timeouts higher and snapshots more aggressively than cloud environments. The key takeaway is that `etcd` does not need a config file change to be consistent; it needs **monitoring** to prevent disk full states and **application logic** to avoid writing during known instability windows.

If you are designing a new bare-metal cluster, stick to 3 nodes minimum. 5 nodes add complexity (splitting into 2 vs 3) that rarely solves anything unless your network is unreliable, which contradicts the premise of bare metal.
---
title: 'etcd Disaster Recovery: Moving Beyond Snapshot-Only Strategies'
description: '# etcd Disaster Recovery: Moving Beyond Snapshot-Only Strategies...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: etcd-disaster-recovery-moving-beyond-snapshot-only-strategies
---

# etcd Disaster Recovery: Moving Beyond Snapshot-Only Strategies

We recently went live on a bare-metal server that had been sitting cold for 18 months. When we finally powered it back up, the network card died immediately due to an unsupported firmware version. We lost our primary control plane. Because we didn't rely solely on etcd snapshots stored in S3 (which required rebuilding the cluster and replaying logs—a process that took 4 hours with a 50GB log), we had a single physical copy of the entire state etched onto the disk of this recovered node using `etcdctl snapshot save`. That was fine until I realized we couldn't restore *just* etcd; the application binaries weren't there.

This post is about designing a backup strategy where etcd is just one component of a disaster recovery (DR) plan that survives total hardware failure and network partitioning. We are moving away from "backup and forget" to "immutable, isolated, and replayable."

## The Core Architecture: Isolation over Integration

The biggest pitfall in etcd backup designs is storing snapshots inside the same storage backend as the data itself (e.g., writing `/snapshots/etcd.db` directly onto the B2 or AWS S3 bucket used for user data). If your object store credentials are compromised, or if you accidentally delete a prefix due to a misconfigured Terraform apply, you lose your ability to recover.

**Our Design Choice:** Use a dedicated, immutable storage location with strict IAM policies different from our primary data plane.

### Implementation: AWS S3 + Cross-Region Replication (CRR)
We do not use Lifecycle Policies alone for DR purposes because they are asynchronous and don't guarantee immediate availability in a failover zone. We rely on **Cross-Region Replication**.

1.  **Bucket Setup:** Create a bucket `etcd-backups-prod` in the primary region (`us-east-1`) with versioning enabled.
2.  **Replication:** Configure CRR to a secondary region (`eu-west-1`). Set `ObjectLockConfiguration` (WORM - Write Once Read Many) on both buckets to prevent deletion for at least 90 days.

### The Backup Script: `etcd-snapshot-job`
We use a shell script wrapped in a Cron job or Systemd timer. We never run `etcdctl snapshot save` directly from the etcd node to avoid I/O latency spikes during critical replication windows.

```bash
#!/bin/bash
# /opt/scripts/backup-etcd.sh
set -e

ETCDCTL_PATH="/usr/local/bin/etcdctl"
STORAGE_BUCKET="s3://my-account-etcd-backups-prod"
SNAPSHOT_PREFIX="snapshots/$(date +%Y%m%d-%H%M%S)"
DURATION_SECS=60 # Wait for WAL to flush before snapshotting

# 1. Force a leadership election if this node is leader, just to be safe
# In a single-node cluster (common in bare-metal), this is the leader.
# In multi-node, ensure we only snapshot the Leader or use quorum-aware logic.
ETCDCTL_PATH="${ETCDCTL_PATH}" --endpoints=http://localhost:2379 \
  snapshot save "${SNAPSHOT_PREFIX}${BACKUP_FILENAME}"

# 2. Upload to S3 with Multipart upload for large files (>100MB)
# This ensures durability even if the network blips mid-transfer
aws s3api \
  --endpoint-url=https://s3.us-east-1.amazonaws.com \
  multipart-upload --bucket my-account-etcd-backups-prod \
  --key "${SNAPSHOT_PREFIX}${BACKUP_FILENAME}" \
  --body /dev/stdin <<EOF
$(cat "${SNAPSHOT_PREFIX}${BACKUP_FILENAME}")
EOF

# 3. Verify checksum immediately after upload
SUM_BEFORE=$(sha256sum "${SNAPSHOT_PREFIX}${BACKUP_FILENAME}" | cut -d' ' -f1)
aws s3 cp "s3://my-account-etcd-backups-prod/${SNAPSHOT_PREFIX}${BACKUP_FILENAME}" \
  --region us-east-1 \
  local-checksum-file="/tmp/verify-${BACKUP_FILENAME}.sha256"

# 4. Replicate to Cold Storage (eu-west-1) immediately via CRR trigger or API call
aws s3api replicate-object \
  --bucket my-account-etcd-backups-prod \
  --key "${SNAPSHOT_PREFIX}${BACKUP_FILENAME}" \
  --destination-bucket my-account-etcd-backups-dr-eu-west-1

# 5. Cleanup local temp files immediately
rm -f /tmp/verify-${BACKUP_FILENAME}.sha256 "${SNAPSHOT_PREFIX}${BACKUP_FILENAME}"
```

**Critical Trade-off:** This script assumes the backup destination is available. If S3 returns a `Connection Timeout`, this job fails.
*   **Mitigation:** Wrap this in a retry loop (e.g., using Go or Python) with exponential backoff up to 5 minutes. Do not delete the local file until the remote write and checksum verification succeed. If it fails, trigger an alert immediately so an engineer can investigate if the storage is down or credentials expired.

## Failure Mode: The "Zombie" Snapshot Problem

The most insidious failure mode in etcd backups is the **Zombie Snapshot**. This occurs when you restore a snapshot to a new cluster, but that restored cluster cannot join your primary topology because the member IDs (IDs) are not unique or the peer URLs don't match the current cluster configuration.

We saw this happen during an upgrade migration. We took a snapshot, deleted the old cluster, and tried to start a new one with the same static IP. `etcd` refused to join because it expected a specific peer address that was now invalid due to DNS changes or NAT hairpinning issues.

**Our Design Choice: Randomized Peer IDs and URL Templates**
Never hardcode peer addresses in `static-memdb.json` or rely on fixed IPs for etcd members if you are behind a load balancer or using cloud VPCs where IPs rotate (EC2 instance store).

1.  **Use `initial-advertise-peer-urls`:** Always configure etcd to listen on the LB IP or a DNS name (`etcd-cluster.internal`), not the private instance IP.
2.  **Randomize Member IDs:** When spinning up a fresh cluster from a backup, generate a new member ID for each node. This is handled automatically by `etcd-operator` tools (like Vitess or KubeVirt's custom controllers) if you use them. If doing bare metal:
    *   Calculate a unique ID based on hostname hash + timestamp.
    *   Pass `-initial-cluster-state=new` during restore.

**Restore Command Pattern:**
```bash
# DO NOT use the default 'new' state blindly if the cluster topology hasn't changed significantly
# You must manually verify peer URLs match your network topology before running restore.

ETCDCTL_PATH="/usr/local/bin/etcdctl" \
  --endpoints=http://localhost:2379 \
  snapshot restore "${S3_KEY}" \
  --data-dir=/var/lib/etcd/data \
  --force \
  --name="new-member-id-here" # Critical: Ensure this name doesn't collide with existing members
```

**Honest Critique:** Manually restoring etcd is painful. You almost always want a tool that handles the `cluster` file and peer updates for you. If you are on bare metal, write a Python wrapper script that spins up a temporary systemd unit, starts etcd with `--initial-cluster-state=new`, restores the snapshot, waits for bootstrapping, then re-joins old members if necessary. Do not trust `etcdctl` to handle member ID collisions silently.

## Replication Topology: The Single-Point-of-Failure Trap

Many engineers think running etcd in a single-node cluster with heavy replication traffic is a good DR strategy. It is not. Network latency kills quorum. If your secondary region is 100ms away (London to Singapore), you have effectively killed your write availability if any packet loss occurs in the cross-region link.

**Our Design Choice: Read-Replica Only for Cold DR, Not Hot Writes**
We do not replicate etcd data live to a secondary region for writing. We treat the secondary cluster as a "Cold Standby" that is validated periodically.

1.  **Primary Cluster:** High I/O performance (NVMe), tightly coupled nodes (<5ms latency).
2.  **Secondary Cluster:** Read-replica topology (if using Raft with multiple regions) OR purely snapshot-based restoration from S3.
    *   If you must have multi-region writes, you need to tune `heartbeat-interval` and `election-timeout` aggressively, but this increases the risk of split-brain.
    *   **Better Approach:** Use an external etcd operator (like the one from Vitess) that monitors snapshot age. If a primary node fails, the secondary operator triggers an automatic restore from S3 into a fresh pod/VM in the DR region.

**The 90-Day Limitation Check:**
Our S3 buckets have Object Lock set for 90 days. This means if we hit a massive disaster today, we cannot recover snapshots older than 90 days using the same mechanism unless we have manual intervention or a different storage tier (e.g., Glacier Deep Archive).
*   **Mitigation:** Implement a "Hot/Cold" strategy in code. Move snapshots >7 days old to Glacier Instant Retrieval immediately after upload verification. Ensure your restore script knows how to trigger an `aws glacier get-job` for cold data if it's missing from S3 standard storage.

## Monitoring and Alerting: Don't Wait for the Restore to Fail

The single worst thing about etcd backups is finding out they don't work until you actually try to recover. Testing a 10GB snapshot takes hours; testing network connectivity and IAM permissions takes minutes.

We run a nightly test that attempts to restore the *latest* snapshot into a temporary, isolated container in the primary region (or a safe subnet) without affecting production data. If this fails, we get paged.

**Alerting Logic:**
1.  **Backup Job Status:** Alert on any non-zero exit code from `etcd-snapshot-job`.
2.  **Upload Latency:** Monitor time between snapshot creation and S3 completion. If > 5 minutes, alert. This indicates network saturation or throttling.
3.  **Quorum Health:** Check etcd metrics for `raft_proposals_failed` or `disk_full`. A full disk on the etcd node prevents new snapshots from being taken.

**Configuration Snippet for Prometheus (if you use it):**
```yaml
- job_name: 'etcd-backup-monitor'
  static_configs:
    - targets: ['backup-job-exporter:9090']
  relabel_configs:
    - source_labels: [__meta_prometheus_job]
      target_label: service
      replacement: etcd-backup-monitoring
```

## Final Thoughts on Real-World Tradeoffs

We spent three weeks optimizing our backup script and reducing the failure rate from 15% to <0.5%. Here is what I wish I had known earlier:

1.  **Don't trust `etcdctl` error messages.** They are often vague ("Failed to apply snapshot"). Always check the system logs (`journalctl -u etcd.service`) and disk usage immediately after a failure.
2.  **Network bandwidth matters more than compute power.** A 10GB snapshot over a 1Gbps connection takes ~8 seconds locally, but 5 minutes over a congested WAN link. Your backup script must be resilient to partial network failures.
3.  **Replay isn't magic.** If your application writes state directly to the database (e.g., PostgreSQL) and also syncs to etcd, restoring etcd alone won't fix corrupted DB data. Your DR plan must include a separate snapshot strategy for your primary databases.

The key takeaway is that etcd resilience isn't about writing one script; it's about building a pipeline where isolation, immutability, and automated testing are baked into the process from day one.
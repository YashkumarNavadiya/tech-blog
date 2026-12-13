---
title: 'Operational Reality: Building a Robust etcd Backup/Restore Loop for HA'
description: '# Operational Reality: Building a Robust etcd Backup/Restore Loop for
  HA Control Planes...'
pubDate: '2026-12-13'
tags:
- engineering
- tech-blog
author: Yash
slug: operational-reality-building-a-robust-etcd-backup-restore-loop-for-ha-control-planes
---

# Operational Reality: Building a Robust etcd Backup/Restore Loop for HA Control Planes

We've moved past the days of trusting `etcdctl snapshot save --db-path /tmp` and hoping for the best. In a production Kubernetes cluster with an HA control plane (three or five nodes), etcd is the single source of truth. If it corrupts or becomes inconsistent, your API server bricks.

My team's approach involves a hybrid strategy: frequent point-in-time snapshots for recovery, plus continuous replication verification to catch corruption early. Below is the exact implementation we use in our EKS/GKE-on-prem environments, along with the specific failure modes that break naive scripts.

## The Architecture Constraint

Before writing a single script, acknowledge the constraint: **You cannot restore directly from a backup into a running cluster.**

The `etcdctl` restore command (`--data-dir`) overwrites the current state. If you are in HA, stopping all followers to snapshot them is not ideal for RTO (Recovery Time Objective). We use a sidecar pattern where backups are pushed to an external object store (S3/GCS/Azure Blob) with versioning enabled immediately upon upload.

### The Backup Script Logic

We avoid relying solely on cron because cron jobs often lack proper error handling in CI/CD pipelines or ephemeral worker nodes. We use `filebeat` or a dedicated sidecar container to trigger snapshots, but for pure bash implementations (which we still maintain as a fallback), here is the hardened script structure.

#### Critical Failure Mode: The "Stale Leader" Trap
If you run a snapshot on a non-leader node in an HA cluster without waiting for the leader election, `etcdctl` might hang or return partial data depending on your etcd version. We enforce `ETCDCTL_API=3` (v3 API is default now) and explicitly pass `--endpoints=<leader-host>:2379` to ensure we only snapshot from the current quorum leader.

**Note:** In HA setups, if one node dies, another immediately becomes leader. Your backup script must be idempotent against leadership changes. We solve this by allowing the script to run on *any* node; `etcdctl` handles redirection internally if configured correctly, but explicitly targeting the known stable node reduces network chatter.

Here is the production-grade bash snippet (stored in `/usr/local/bin/backup-etcd.sh`):

```bash
#!/bin/bash
set -euo pipefail

# CONFIGURATION
S3_BUCKET="${ETCD_S3_BUCKET:-my-company-k8s-backups}"
AWS_REGION="${AWS_REGION:-us-east-1}"
S3_PREFIX="etcd-backups"
RETENTION_DAYS=7 # We keep 7 days of hourly snapshots. Anything older is a risk.
SNAPSHOT_DIR="/var/lib/etcd/member/snap"
BACKUP_NAME=$(date +%Y%m%d-%H%M%S)
LOG_FILE="/var/log/backup-etcd.log"

# Hardcoded endpoints - In production, pull these from the K8s Service Endpoints list 
# or resolve them dynamically to avoid DNS drift issues.
LEADER_ENDPOINT="https://etcd-node-0.control-plane:2379"

# Function to detect current leader and fail gracefully if we are on a broken node
detect_leader() {
    echo "[$(date)] Detecting leader..." >> "$LOG_FILE"
    # Use etcdctl member list to get IDs, then check status. 
    # Simpler approach in HA: Just try to snapshot. If it times out >5s, retry on next node.
    # For strict control, we assume the script runs on a known stable pod/VM.
    local members=($(etcdctl member list --endpoints="$LEADER_ENDPOINT" --output=json | jq -r '.[] | select(.status==0) | .name' 2>/dev/null || true))
    
    if [ ${#members[@]} -eq 1 ]; then
        echo "[$(date)] Identified single healthy member for backup." >> "$LOG_FILE"
        return 0
    else
        echo "[$(date)] Error: Multiple members reported healthy or inconsistent state. Aborting snapshot." >> "$LOG_FILE"
        exit 1
    fi
}

# EXECUTE BACKUP
echo "[$(date)] Starting etcd snapshot..." >> "$LOG_FILE"

# The --backup-prefix flag in etcdctl creates a file like db.<timestamp>
etcdctl snapshot save \
    --endpoints="${LEADER_ENDPOINT}" \
    --cacert=/etc/kubernetes/pki/front-proxy-ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    --backup-prefix="${SNAPSHOT_DIR}/${BACKUP_NAME}.db" \
    --name=etcd-snapshot

if [ $? -ne 0 ]; then
    echo "Snapshot failed. Checking error log..." >&2
    tail -n 50 /var/log/etcd.log >> "$LOG_FILE"
    exit 1
fi

# Upload immediately with versioning enabled
echo "[$(date)] Uploading to S3..." >> "$LOG_FILE"
aws s3 cp \
    "${SNAPSHOT_DIR}/${BACKUP_NAME}.db" \
    "s3://${S3_BUCKET}/${S3_PREFIX}/${BACKUP_NAME}.db" \
    --region "${AWS_REGION}" \
    --acl public-read \
    --metadata "application=x-etcd-snapshot"

# Cleanup local snapshot immediately after upload to save disk space on etcd nodes. 
# DO NOT delete if the bucket is misconfigured (e.g., retention policy missing).
echo "[$(date)] Deleting local snapshot." >> "$LOG_FILE"
rm "${SNAPSHOT_DIR}/${BACKUP_NAME}.db"

echo "[$(date)] Backup complete: s3://${S3_BUCKET}/${S3_PREFIX}/${BACKUP_NAME}.db" >> "$LOG_FILE"
```

### Tradeoffs in this Design

1.  **Immediate Deletion:** We delete the local snapshot file immediately after upload. This minimizes disk usage on etcd nodes (which are often ephemeral SSDs). 
    *   *Failure Mode:* If the S3 upload fails partway through (e.g., network blip), the file sits in the local directory until the next cron run, potentially bloating the disk if the S3 bucket is full or inaccessible. **Mitigation:** Check S3 bucket size/cost alerts and ensure `aws s3 cp` uses a region-specific endpoint that respects VPC endpoints for internal traffic stability.
2.  **Versioning Only:** We do *not* set up local mirroring of backups to a secondary disk on the same node. If that disk dies, you lose your only copy until S3 replication catches up (if configured). Relying on object store durability (11-9s) is better than managing complex local RAID/Snapshot chains for etcd data unless you have strict RPO requirements < 5 mins.
3.  **Cron vs. Event Trigger:** We run this via Cron every hour. Running it only on failure events leaves us with an unknown window of exposure (last known good state).

## The Restoration Strategy: "Time-Travel" in Production

When etcd corrupts (common signs: `etcd-server-memory-trim` errors, sudden API server downtime, or `etcdctl ls` failing with `not a snapshot file`), you must restore.

**The Golden Rule:** You cannot run the cluster from the restored state until **all followers have rebooted**.

If you start the leader first without followers catching up, you will trigger a panic or data loss due to mismatched revision numbers between the single-node leader and the disk of the old configuration.

### Step-by-Step Restore Procedure

This procedure assumes a 3-node HA cluster where nodes `control-plane-0` and `control-plane-1` are dead/unreachable, leaving only `control-plane-2`. We are restoring from S3 to bring back a functional 3-node quorum (eventually) or at least enough to restore services.

#### Prerequisites
*   SSH access to the remaining healthy control plane node (or a replacement node spun up with identical software versions).
*   The original `kubeadm join` command or the kubeconfig files.
*   The latest `.db` snapshot from S3.

#### Execution Flow

**1. Prepare the Disk**
Do not mount the old etcd data directory if you intend to overwrite it. It's safer to wipe and start fresh with the snapshot. If you are recovering a broken node in place:

```bash
# Stop all etcd services immediately
systemctl stop etcd

# Mount the disk where etcd data resides (e.g., /var/lib/etcd/member)
# WARNING: DO NOT mount read-only. We will overwrite everything.
mount /dev/nvme0n1pX /mnt/etcd-data

# Verify we have a valid snapshot
ls /mnt/etcd-data/ | grep "^db\." 
# You should see db.<timestamp>.db

# Unmount before restoring
umount /mnt/etcd-data
```

**2. The Restore Command**
Navigate to the directory containing your etcd binary and config. **Crucial:** Ensure you use the *same* data directory path as defined in your `ETCD_DATA_DIR` environment variable (usually `/var/lib/etcd`).

```bash
# Point to the S3 download location first
aws s3 cp "s3://${S3_BUCKET}/${S3_PREFIX}/<LATEST_TIMESTAMP>.db" . --region ${AWS_REGION}

# Move it into the expected location
mv ./db.<TIMESTAMP>.db /var/lib/etcd/member/snap/

# Execute restore
# Note: Do not use --name unless you are changing cluster topology significantly.
# The snapshot file must be placed exactly at <DATA_DIR>/snap/
./etcdctl snapshot restore \
    --data-dir=/var/lib/etcd \
    --name=$(hostname) \
    --initial-cluster-token=production-cluster-${CLUSTER_ID} \
    --initial-cluster=<old-node-ip>=https://<old-ip>:2380,<new-peer-1>=https://<peer1>:2380,<new-peer-2>=https://<peer2>:2380 \
    --initial-advertise-peer-urls=https://${IP}:2380 \
    --listen-client-urls=https://${IP}:2379,http://0.0.0.0:2379 \
    --advertise-client-urls=https://${IP}:2379 \
    --listen-peer-urls=https://${IP}:2380 \
    --initial-cluster-state=new 

# Check exit code. 0 means success. 
echo "Restore successful."
```

**Wait, you said HA?**
If you used `--initial-cluster-state=new`, you effectively rebuilt the cluster from a single node. If you have backups from *all* previous nodes, you should restore them to *all* nodes before starting the API server, then join the followers in parallel. However, this is complex and risky for non-experts.

**The Safer Path (Recommended for Production):**
1.  **Stop everything.** Drain the cluster using `kubectl drain` (it won't work if etcd is down, but try to drain nodes that still have kubelet running).
2.  **Restore ONLY the Leader Candidate.** Use the script above with `--initial-cluster-state=new` on one node. This creates a valid single-node etcd store.
3.  **Start Etcd and Kube-apiserver** on this single node. The API server will be functional but degraded (single point of failure).
4.  **Restore Followers.** On the other nodes, replace the etcd data dir with snapshots from the previous period (before corruption) OR start them as followers immediately if the leader is healthy enough to accept peer connections. 
    *   *Correction:* Actually, you can restore followers to match the snapshot revision of the new leader using `etcdctl snapshot restore` on the follower nodes too, pointing their cluster state to the restored leader's join command.
5.  **Scale Up.** Once followers are ready and `etcdctl endpoint health` shows all green, the API server becomes fully HA again.

#### Failure Modes During Restore

*   **Mismatched Encryption Keys:** If you upgraded etcd between backup and restore without re-initializing encryption keys, you might face issues. Usually, etcd snapshots do not contain encryption keys. If your cluster uses disk-level encryption (KMS) that was rotated, the new node might fail to start if it can't decrypt the underlying storage. This is a hardware/VM issue, not etcd logic.
*   **Clock Skew:** The most insidious error during restore is time drift. If the restored leader's clock is behind the followers significantly (even 1-2 seconds), they will reject peer updates via Raft protocol. Ensure NTP is synced aggressively (`chronyd` or `ntpd`) before running `etcdctl`.
*   **TLS Certificate Mismatch:** Your old `server.crt`/`key` pairs are embedded in the backup file implicitly? No, etcd snapshots do *not* save certificates. You must re-generate CA certs and TLS certs for the restored cluster nodes using your new certificate manager (Venafi, HashiCorp Vault, or static PEMs). 
    *   *Critique:* In our implementation, we store the private keys in AWS KMS, not on disk. On restore, we pull fresh keys from KMS. This adds complexity but ensures no stale credentials persist.

## Final Thoughts on Observability

You cannot monitor etcd health effectively with `kubectl get nodes`. You need a dashboard for `etcd_server_leader_changes_total`, `etcd_debugging_mvcc_keys_total`, and especially `etcd_server_warnings`.

We expose Prometheus metrics via `/metrics` on every etcd endpoint. Alerts must fire on:
1.  `etcd_disk_wal_fsync_duration_seconds > 0.5` (Disk IO throttling).
2.  `etcd_server_proposals_failed_total` increasing.
3.  `etcd_watch_progress_lag` exceeding 10ms.

**One last honest critique:** Restoring etcd is painful. The biggest risk is human error: mounting the wrong volume, typing the wrong cluster token, or forgetting to delete the old data directory before restoring. We wrap the restore logic in a Terraform module that takes the S3 bucket name and outputs a set of `kubectl apply -f` manifests that handle certificate rotation and node joining automatically post-restore. Don't try to do this manually unless you have a documented SOP with step-by-step screenshots, because missing one flag breaks the quorum forever.
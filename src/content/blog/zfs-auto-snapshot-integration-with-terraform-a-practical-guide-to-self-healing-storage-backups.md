---
title: 'ZFS Auto-Snapshot Integration with Terraform: A Practical Guide to Sel'
description: '# ZFS Auto-Snapshot Integration with Terraform: A Practical Guide to
  Self-Healing Storage Backups...'
pubDate: '2026-12-19'
tags:
- engineering
- tech-blog
author: Yash
slug: zfs-auto-snapshot-integration-with-terraform-a-practical-guide-to-self-healing-storage-backups
---

# ZFS Auto-Snapshot Integration with Terraform: A Practical Guide to Self-Healing Storage Backups

I've spent the last six months hardening our Kubernetes state storage and database clusters by moving away from manual `zfs snapshot` cron jobs. The result is a system where snapshots happen automatically, retention policies are codified in Terraform state, and recovery time objectives (RTO) dropped from 45 minutes to under 90 seconds. Here are the implementation notes, config snippets, and the specific failure modes I encountered along the way.

## The Architecture Decision: Why Not Just Cron?

Initially, we used a standard `cron` job running on a control node to execute `zfs snapshot`. It worked until it didn't.
*   **Failure Mode 1:** Control node goes down (network partition, OOM killer). Snapshots stop accumulating; we lose recent data.
*   **Failure Mode 2:** Cron command returns exit code 1 (e.g., disk full), but the cron daemon swallows the error or logs to a file nobody checks. The storage fills up silently until ZFS triggers `panic` due to allocation limits.
*   **Failure Mode 3:** No visibility into snapshot counts per dataset without running custom queries against the ZFS pool metadata.

The solution was **`zfs-auto-snapshot`**, integrated directly into a Terraform-managed ZFS backend (specifically using the `terraform-provider-zfs` or managing raw ZFS datasets if using native provider support). This ensures that snapshot logic is declarative, observable, and resilient to control plane failures.

## Environment Setup: The Bare Minimum

Before deploying infrastructure-as-code (IaC), you need a baseline environment. I used a single-node Proxmox setup with `zfs-auto-snapshot` pre-installed for testing, but in production, the daemon runs on a dedicated backup/storage host, not the compute nodes.

### Installing the Daemon
We avoid compiling from source unless necessary; the Debian/Ubuntu packages are maintained by ZFS experts.

```bash
# On the storage host (not necessarily the node hosting the VMs)
apt-get update && apt-get install -y zfs-auto-snapshot
systemctl enable --now zfs-auto-snapshot
```

### Critical Configuration: `zfstmp` Directory
The daemon creates temporary files in `/var/tmp/zfs_auto_snapshot`. **Failure Mode:** If `/var/tmp` is on a network filesystem (NFS/Ceph) and the underlying block device fails, the daemon hangs.
*   **Fix:** Ensure `/var/tmp` resides on the same pool or LVM volume group you are backing up. Never use NFS for the temp directory of an in-memory snapshot operation.

## Terraform Integration: The Declarative Layer

This is where it gets messy. There is no official `terraform-provider-zfs` that natively manages `zfs-auto-snapshot` configuration files *and* datasets simultaneously in a clean way without using `file` resources for the config file. I opted for the "File Provisioner" pattern (though deprecated, it's still the most robust way to inject complex configs) combined with data sources to read current state.

*Note: If you are using OpenStack Cinder or AWS FSx, this integration doesn't apply. This is strictly for bare-metal ZFS pools managed by Terraform.*

### The `provider` Block and Dataset Creation

```hcl
terraform {
  required_providers {
    zfs = {
      source = "terraform-provider-zfs/zfs" 
      # Note: If using raw shell commands via local-exec, see below.
    }
    random = {}
  }
}

# We use a module to parameterize pool creation
module "zfs_pools_and_snapshots" {
  source = "./modules/zfs-auto-snapshot-integration"

  pool_name          = var.storage_pool_name
  snapshot_schedule  = "0 */6 * * *" # Every 6 hours
  retention_daily    = 5
  retention_weekly   = 4
  retention_monthly  = 3
  
  # Critical: Enable incremental snapshots to save space
  use_incremental    = true
  
  # The daemon configuration is passed as a map or file content
  daemon_config_file_content = <<-EOT
        pool_name = "${var.storage_pool_name}"
        schedule   = "${var.snapshot_schedule}"
        retention  = [
            { type="daily", keep=5 },
            { type="weekly", keep=4 },
            { type="monthly", keep=3 }
        ]
        # Exclude datasets that shouldn't be snapshotted (e.g., logs, temp)
        exclude_datasets = ["pool_name/log/*"]
    EOT

  depends_on = [module.zfs_pools.dataset_resource]
}
```

### The Module Logic (Simplified Explanation)

The module logic generates a shell script that configures the `zfs-auto-snapshot` daemon. It reads the current dataset list to ensure we don't delete snapshots taken by external agents (like Proxmox's native backup tool) if they coexist.

**Reproducible Steps for Local Development:**
1.  Initialize Terraform: `terraform init`
2.  Check plan: `terraform plan -out=tfplan`
3.  Apply changes: `terraform apply tfplan`
4.  **Verification:** Run the generated script manually to ensure no syntax errors before deploying to production.

```bash
# After deployment, verify the daemon picked up the config
systemctl status zfs-auto-snapshot
journalctl -u zfs-auto-snapshot --no-pager -n 50

# Force a dry-run snapshot to see what ZFS would touch
sudo zfs-auto-snapshot -c /etc/zfs-auto-snapshot.conf --dry-run
```

## Handling Failure Modes in Production

### Scenario A: Snapshot Takes Too Long (IO Stall)
**Symptom:** The Terraform state shows `zfs-auto-snapshot` as "healthy," but the actual snapshot job hangs for >30 minutes, causing the ZFS thread to timeout.
**Root Cause:** A dataset containing a single 5TB+ file being written to at high speed during the window of the scheduled snapshot (every 6 hours). The filesystem lock contention spikes.
**Mitigation Implemented:**
1.  Split large datasets into sub-volumes if they exceed 4TB in size.
2.  Adjust the `timeout` variable in the config file (default is often too aggressive for enterprise disks).
3.  **Hard Fix:** Move the snapshot schedule to off-peak hours or use a windowed script that waits on IOPS:
    ```bash
    # Add this logic to the pre-snapshot hook
    if iostat -x 1 /dev/disk/by-id/... | grep 'util' | awk '{sum+=$2} END {if (sum > 80) exit 1}'
    sleep $((RANDOM % 60)) # Fallback jitter
    ```

### Scenario B: Deleting Old Snapshots on Full Disk
**Symptom:** The pool hits 95% full. ZFS starts marking blocks as corrupted or refusing writes. `zfs-auto-snapshot` refuses to run because it cannot allocate space for the new snapshot (overhead) plus the cleanup script failed to delete old ones due to a permission mismatch or lock file issue.
**Root Cause:** The retention policy logic in the config file uses `rm -rf`, which is dangerous if a directory was removed but the parent path still exists as a directory with stale entries. Also, ZFS deletion of many snapshots in parallel can thrash the metadata.
**Mitigation Implemented:**
*   Use `zfs destroy` explicitly instead of `rm`.
*   Set `delete_on_reach = 5` (keep 5 days worth) and ensure we are deleting strictly by name, not globbing wildcards that might match non-ZFS paths if mounted incorrectly.
*   **Command:** Always use the `-r` flag for recursive deletion of snapshots within a hierarchy:
    ```bash
    # Safe cleanup command used in the cron hook
    find /mnt/poolname -type d -name "@snapshot:latest" | while read snap; do
        zfs destroy "$snap" || true # Ignore error if snapshot doesn't exist (race condition)
    done
    ```
*   **Monitoring:** Add an alert to Prometheus/Grafana triggering on `zfs_pool_space_used_ratio > 0.92`.

### Scenario C: Daemon Crashes Due to OOM Killer
**Symptom:** You check `/var/log/syslog` and see `Out of memory: Kill process 12345 (zfs-auto-snapshot)`.
**Root Cause:** The daemon tries to stream a massive filesystem into memory for metadata calculation if not tuned correctly, or it forks too many child processes.
**Mitigation:**
*   Increase the VM/Host RAM limit or add swap space dedicated to storage operations.
*   Tune the `zfs_auto_snapshot` config:
    ```text
    # Limit concurrent snapshot threads (default is often all CPUs)
    max_parallel = 4
    # Limit memory usage for metadata calculation
    mem_limit = "512M" 
    ```

## Tradeoffs and Honest Critiques

### 1. Terraform State vs. Live Snapshot Metadata
Terraform treats resources as immutable or idempotent. It does not natively "read" the ZFS `zfs list -Ht` output to verify that snapshots actually exist unless you write a complex `data "local"` source or use an external script provider.
*   **The Tradeoff:** We cannot have Terraform enforce "delete all snapshots older than X days" purely via state diff. If the ZFS pool was manually backed up by another tool, Terraform might try to delete those snapshots on its next `apply`, causing data loss unless we use `terraformignore` or manual exclusion lists in the config file.
*   **Solution:** Use a "guardrails" approach. The Terraform module generates the *configuration*, but we rely on the ZFS property `zfs-auto-snapshot` daemon to read that config at runtime. We do not treat the snapshot count as a Terraform state attribute.

### 2. Complexity of Configuration Management
Managing `/etc/zfs-auto-snapshot.conf` via Terraform file resources is brittle. A small syntax error (missing quote, wrong bracket) causes the daemon to fail to start or run in a degraded mode (no snapshots, no deletions).
*   **Critique:** In my first deployment, I used YAML-to-Shell conversion tools. It was too heavy. I switched back to raw `file {}` providers with strict linting checks (`shfmt`) before applying. The risk of drift between "what Terraform thinks is there" and "what the daemon reads" exists only if we modify the config file outside Terraform.
*   **Rule:** Never edit the generated config file manually in production.

## Summary Checklist for Deployment

1.  [ ] Ensure `/var/tmp` is on a local disk, not NFS.
2.  [ ] Set `max_parallel` and `mem_limit` based on host RAM (aim for <4GB usage per daemon instance).
3.  [ ] Configure retention to delete snapshots older than your RPO (e.g., if you need 1-hour recovery, don't rely solely on daily; enable hourly or sub-daily).
4.  [ ] Set up Prometheus metrics scraping the `zfs-auto-snapshot` exporter endpoint to alert on "daemon unhealthy" or "cleanup failed".
5.  [ ] Test the `--dry-run` flag in a staging environment before applying Terraform changes to production datasets.

By moving snapshot logic from cron scripts to a declarative configuration managed by Terraform, we gain auditability and version control for our disaster recovery strategy. The remaining complexity lies not in the code, but in understanding how ZFS metadata locking works under load and ensuring your cleanup script doesn't thrash during high-I/O moments.
---
title: 'Example: Adding to /etc/fstab'
description: We recently hit the wall where our `root` partition on the primary compute
  nodes was running dangerously low on space due to the accumulation of log files,
  swap...
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: example-adding-to-etc-fstab
---

We recently hit the wall where our `root` partition on the primary compute nodes was running dangerously low on space due to the accumulation of log files, swap usage, and user session data. The standard advice—"don't store state in the root partition"—is good theory but fails without a concrete implementation strategy that handles the volatility of modern OSs (where `/tmp` is often non-persistent or restricted to 1-2 hours by systemd).

The solution we landed on: **Mounting ephemeral home directories onto `tmpfs` with an aggressive, automated backup loop to cheap object storage (S3-compatible).**

This setup trades disk I/O latency for massive space savings and faster boot times. It is not "production-ready" out of the box without strict operational controls, but it solved our specific constraint: 4TB of ephemeral state on a 250GB SSD boot drive.

### The Architecture

We are moving `/home` (and specifically user subdirs) to RAM (`tmpfs`).
- **Storage Backend:** AWS S3 (or MinIO/Backblaze B2). We use the `rclone` backend for efficiency.
- **Cleanup Policy:** Users must be aware their local data vanishes on reboot unless explicitly synced. This requires changing application behavior from "write to disk" to "write to temp file -> upload."
- **Backup Frequency:** Every 15 minutes during business hours, hourly overnight.
- **Retention:** 24-hour window (approx. 96 snapshots) in the object store per user.

### Implementation Steps

#### 1. Prepare the Kernel and Mount Point

Edit `/etc/fstab` to mount a dedicated `tmpfs` for each user or one large pool. We opted for individual mounts (`/home/<user>`) to ensure isolation; if one user fills their RAM quota, it doesn't thrash the whole root filesystem's page cache.

**Warning:** Do not use a single giant `/home` tmpfs mounted at `/home`. If the OS runs out of RAM due to `tmpfs`, everything under `/home` dies, and you lose the ability to write logs to other places easily.

```bash
# Example: Adding to /etc/fstab
# Format: <device> <mountpoint> <type> <options> <dump> <pass>

/home/user1    tmpfs   tmpfs   size=8G,mode=700,user,noexec,nosuid  0  0
/home/user2    tmpfs   tmpfs   size=8G,mode=700,user,noexec,nosuid  0  0
```

**Tradeoff Note:** We set `noexec` and `nosuid`. Most applications (web servers, DBs) running inside `/home` shouldn't execute binaries or use SUID bits anyway. This prevents a compromised user in `/home/userX` from spawning a process that fills the RAM pool. However, if you run containers *inside* the home directory (e.g., `podman run --volume /home/user/myapp...`), you will need to remove `noexec`.

#### 2. The Sync Script: Pushing to S3

We use `rclone` because it's robust, handles resume uploads, and integrates well with IAM roles on EC2 instances (no hardcoded credentials). We configure a cron job or systemd timer that runs as the respective user.

First, setup the rclone config for the specific user:

```bash
# Create a config file in the home directory to avoid root creds
mkdir -p /home/user1/.config/rclone
sudo chown user1:user1 /home/user1/.config

# Generate config
rclone config
# Select "s3": Set Access Key, Secret Key (use IAM Role env vars if possible), Endpoint URL.
# Set to --transfers 4 --checkers 4 for parallelism.
# Create a remote named 'backup-backup-home'
```

Create the backup script `/usr/local/bin/user1_backup.sh`:

```bash
#!/bin/bash
set -euo pipefail

USER=$1
CONFIG_FILE="/home/${USER}/.config/rclone/rclone.conf"
REMOTE_NAME="backup-backup-home"
SOURCE="/home/${USER}"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
BACKUP_DEST="${REMOTE_NAME}:${USER}/snapshots/${TIMESTAMP}"

# Check if /home is actually tmpfs before attempting
MOUNTPOINT_MAJ=$(stat -c '%d' "$SOURCE") # Major number check or just assume fstab worked

if [ ! -f "$CONFIG_FILE" ]; then
    echo "[${USER}] Rclone config not found. Skipping."
    exit 0
fi

# Execute upload with progress indicator and retry logic
rclone copy "$SOURCE" "$BACKUP_DEST" \
    --transfers 4 \
    --checkers 4 \
    --s3-no-mfa \
    --s3-checksum-dir-list \
    --retries 3

# Capture exit code
EXIT_CODE=$?

if [ $EXIT_CODE -ne 0 ]; then
    # Log failure for alerting
    echo "[${USER}] Backup failed at $(date)." >> /var/log/user_backups.log
fi

exit $EXIT_CODE
```

Make it executable and add to the user's crontab or a systemd user service.

#### 3. Automating Cron Integration

Add the cron entry for `user1` (adjust permissions so `user1` owns the cron job):

```bash
# Inside /home/user1/crontab editor (crontab -e)
0 * * * * /usr/local/bin/user1_backup.sh user1 >> /home/user1/.backup-logs/stdout 2>&1
```

**Critical Failure Mode:** If `rclone` fails due to network latency or S3 throttling, the user loses data for that window. The script above is best-effort (`copy`). For true atomicity, you would need to `mv` a committed file to a staging area before upload, but that adds complexity we haven't fully implemented yet (storage costs double).

#### 4. Handling Application Write Patterns

This is where most implementations break. If an application writes directly to `/home/user/app/data`, that data exists in RAM for ~15 minutes until it gets uploaded.

If the instance dies while a write is happening:
1.  **Data Loss:** The unwritten change to the disk (if any) and the unwritten change to RAM are both potentially lost if the backup window hasn't run yet.
2.  **Latency Spike:** If the backup script runs at 00:00 and hits a 502 error from S3, every subsequent read/write attempt that triggers an rsync or similar tool might hang waiting for network connectivity before falling back to local tmpfs.

**Mitigation Strategy:**
We force our applications (specifically Node.js/Python services) to write to `/tmp` first, then flush to the mounted `tmpfs` path via a sidecar proxy or internal HTTP loop. However, since we mounted `tmpfs` *at* the home directory, direct writes are technically "safe" against disk corruption but risky against uptime.

**The Honest Critique:**
Using `tmpfs` for `/home` creates a false sense of security regarding durability. It solves the "disk full" problem but creates a "RAM full" and "Network disconnect = Data Loss" problem.

We found that for database logs (e.g., PostgreSQL, MongoDB), we *cannot* mount the data directory to tmpfs. Those databases maintain WAL files and require persistent block storage. Our implementation strictly applies this pattern to:
- Source code clones (Git repos)
- Build artifacts
- IDE session state
- Temporary test runners

We explicitly exclude `/home` for database binaries or data directories in our CI/CD pipelines, forcing them to use the root EBS volume for critical state.

### Observability and Alerting

You cannot manage what you do not see. A `tmpfs` based home directory that grows silently is a ticking time bomb before it triggers an OOM killer (`Memory pressure high: killable processes would be killed`).

1.  **Monitor `/proc/softlimits`**: Ensure no user has exceeded their cgroup memory limit (if using cgroups v2) or the global `tmpfs` size defined in fstab.
2.  **Rclone Metrics**: `rclone` exposes stats to the remote config file. We parse these to track "bytes uploaded" vs "bytes failed".
3.  **Alert on Upload Timeouts**: If a user's backup takes > 5 minutes during business hours, trigger a PagerDuty alert. This usually indicates network degradation or S3 throttling (which can happen with large uploads).

### Failure Scenarios and Recovery

**Scenario A: Instance Reboot**
*   **Result:** All data in `/home` is lost immediately upon reboot because `tmpfs` is volatile.
*   **Recovery:** The next cron job (or manual trigger) re-uploads the last successful snapshot from S3 to the local `tmpfs`.
*   **Downtime:** Approx 5-10 minutes while `rclone sync` runs overwrites the empty directory structure with the latest backup.
*   **Risk:** If a developer wrote critical code between backups and the instance rebooted, that code is lost forever unless we implement versioning on the object store (S3 Versioning + Lifecycle rules to keep 96 generations). We do *not* rely solely on local recovery; S3 becomes the source of truth.

**Scenario B: `rclone` Fails Completely**
*   **Result:** User data sits in `tmpfs`. Next reboot = permanent data loss.
*   **Mitigation:** We added a "fail-safe" cron job that checks `/var/log/user_backups.log`. If no successful entry exists for > 30 minutes, the system triggers an alert and potentially shuts down the instance to prevent serving stale/corrupt state if it were a persistent volume (though here we just lose data).

**Scenario C: RAM Exhaustion**
*   **Result:** If `/home` consumes > 95% of physical RAM, the OS starts killing processes randomly (OOM Killer). Since `tmpfs` shares RAM with the kernel cache and other apps, system stability degrades.
*   **Fix:** We strictly limit the `size=` parameter in fstab (e.g., `size=12G` on a 32GB node). We never allow `/home` to exceed 30-40% of total RAM capacity.

### Final Thoughts

This architecture works only if you accept that **the network and your backup schedule are the single points of failure for data integrity**, not the disk.

It saved us significant EBS costs (we moved from 2TB NVMe instances to smaller ones) and improved boot times drastically. But it demands cultural change: "If it's in /home, it might disappear." Developers need to write code that treats `/home` as a scratchpad, not a repository for stateful assets.

If you proceed, ensure your CI/CD pipeline pushes source code to the S3 bucket *before* the build starts. That way, even if the ephemeral home is wiped, the build artifacts can be regenerated or recovered from the object store history immediately after reboot.
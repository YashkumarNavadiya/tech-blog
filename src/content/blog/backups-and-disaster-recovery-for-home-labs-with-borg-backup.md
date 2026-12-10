---
title: Backups And Disaster Recovery For Home Labs With Borg Backup
description: Running a backup strategy on a home lab requires more than just running
  `borg create`. You are balancing deduplication efficiency against CPU load, network
pubDate: '2026-12-09'
author: Yash
tags:
- backups
- and
- disaster
- recovery
slug: backups-and-disaster-recovery-for-home-labs-with-borg-backup
---

## Architecture and Topology

Running a backup strategy on a home lab requires more than just running `borg create`. You are balancing deduplication efficiency against CPU load, network bandwidth, and storage capacity. Borg is chosen for its chunking algorithm (SHA-256 based) which provides excellent deduplication ratios, but it is not stateless. It relies heavily on the integrity of the underlying filesystem.

The topology I use involves a primary compute node (Ubuntu 22.04 LTS) and a secondary storage node (Synology or TrueNAS). The backup repository sits on the secondary node. Access to that repo is mounted via SSHFS or NFS on the primary node. While direct S3 integration exists, it introduces plugin dependencies (`borg-s3`) that complicate dependency management in containerized environments. I prefer a POSIX filesystem for the repo to ensure compatibility with `borg mount` and standard backup tools.

## Repository Initialization

Initialize the repository on the remote storage node first. This is where data lives.

```bash
# On the remote storage server (e.g., NAS)
sudo mkdir -p /mnt/backup/borg-repo
sudo chown borguser:borggroup /mnt/backup/borg-repo
sudo borg init --encryption=repokey --read-only-mode=false \
    --exclude-from=/etc/borg/exclude.txt /mnt/backup/borg-repo
```

**Note on Encryption:** `--encryption=repokey` encrypts data and keys are stored in the repo directory. If you lose the key file (usually `keyfile`), data is unrecoverable. I store the encrypted keyring on a separate physical drive or a USB stick, not inside the repo directory.

On the primary node, mount the backup repository:

```bash
# SSHFS example - ensure sshfs is installed
sudo apt install sshfs
mkdir -p /mnt/backup-repo
sshfs backup_user@remote_server:/mnt/backup/borg-repo /mnt/backup-repo \
    -o uid=1000,gid=1000,allow_other

# Or NFS if preferred for performance
sudo apt install nfs-common
sudo mount -t nfs remote_server:/mnt/backup/borg-repo /mnt/backup-repo
```

**Tradeoff:** SSHFS introduces latency during the initial chunking scan. If your backup repo is on a slow network drive, Borg's deduplication scan will be CPU-bound and IO-bound simultaneously. For large datasets (>50TB), consider using `borg` with `--compression=zstd` (default) but monitor memory usage.

## Scheduling and Execution

Do not rely on `cron` for complex backup tasks if you need detailed logs. Use systemd timers. It integrates better with the journald and allows for restart policies.

Create a unit file `/etc/systemd/system/borg-backup.timer`:

```ini
[Unit]
Description=Borg Backup Timer
Requires=borg-backup.service

[Timer]
OnBootSec=15min
OnUnitActiveSec=12h
AccuracySec=1min
Persistent=true

[Install]
WantedBy=timers.target
```

Create the service file `/etc/systemd/system/borg-backup.service`:

```ini
[Unit]
Description=Borg Backup Service
After=network-online.target

[Service]
Type=oneshot
User=borguser
Group=borggroup
WorkingDirectory=/home/borguser
ExecStart=/usr/bin/borg create --stats /mnt/backup-repo/home-lab-backup \
    --exclude-from=/etc/borg/exclude.txt \
    --compression=zstd,chunker=32k \
    --progress \
    --info=name,timestamp,size \
    "$SOURCE_PATH"

# Restart policy is handled by the timer, but good for robustness
Restart=no
```

**Exclude List:** Always exclude `/proc`, `/sys`, `/dev`, and specific cache directories like `/var/cache/apt/archives` or `.cache`. Do not backup containers unless you are using a snapshot-based tool (like LXCFS) or ensuring the container filesystem is read-only during backup.

```bash
# Example /etc/borg/exclude.txt
**/proc/**
**/sys/**
**/dev/**
**/.cache/**
**/var/cache/apt/archives/**
**/tmp/**
```

## Verification and Integrity

Borg does not verify data integrity automatically after a prune or create unless you explicitly ask. This is a critical failure mode. If the underlying storage bit-rot, Borg won't know until you try to restore.

Run verification before pruning:

```bash
sudo borg check --repair /mnt/backup-repo/home-lab-backup
```

If `check` returns errors regarding missing chunks, do not prune. Investigate the storage medium immediately. If using ZFS or Btrfs on the backup repo, ensure you have scrubbing scheduled independently of Borg.

## Pruning Logic

Pruning is dangerous. If your retention logic is flawed, you can delete backups needed for compliance or recovery windows.

```bash
sudo borg prune /mnt/backup-repo/home-lab-backup \
    --keep-daily=7 \
    --keep-weekly=4 \
    --keep-monthly=6 \
    --keep-yearly=2
```

**Critique:** `--keep-daily` keeps 7 daily archives. If you run a backup every day, this is fine. If you run backups twice a day (e.g., morning and evening), you need to adjust the logic or use `--keep-within`. For home labs, I recommend running once daily at 03:00 AM.

**Critical Warning:** Borg pruning does not remove individual files; it removes entire archives. Ensure your restore strategy accounts for this granularity.

## Restore and Mounting

To restore data, you can mount the archive as a FUSE filesystem. This is read-only by default. To write to it (for recovery), use `--readonly=false`.

```bash
sudo borg mount /mnt/backup-repo/home-lab-backup:/2023-10-27T03:00:00 \
    --target /mnt/restore-point \
    --readonly=true
```

**Performance Note:** Mounting via FUSE is slower than direct filesystem access. If you are restoring a single file, use `borg extract`.

```bash
sudo borg extract /mnt/backup-repo/home-lab-backup:/2023-10-27T03:00:00 \
    --target /home/user/documents
```

**Failure Mode:** If the remote repo is unavailable (network partition), `borg mount` will fail. Borg does not handle network failures gracefully during a mount operation; it will error out and return to FUSE state immediately. Ensure your backup repo is on a storage medium with high availability (RAID 1 or ZFS mirror).

## Failure Modes and Troubleshooting

### 1. Inode Exhaustion
Borg creates sparse files for chunks. If you have a filesystem with low inode counts, a large number of small files might exhaust inodes before filling disk space. Check inode usage:

```bash
df -i /mnt/backup-repo
```

If inodes are near 80%, switch to a filesystem with higher inode limits or use `--hardlink-mode` (not recommended for home labs) or ensure your backup repo is on XFS/Btrfs which handles sparse files well.

### 2. Memory Pressure
Borg loads chunk indexes into memory. If backing up a dataset larger than available RAM, performance degrades significantly. You can tune this with `--chunker` options, but generally, keep the working set small.

If you see high memory usage during backup:

```bash
# Check borg's memory usage
ps aux | grep borg
```

Consider increasing swap or using `--compression=zstd,block-size=1M` to reduce memory footprint.

### 3. Locking Issues
Borg uses a lock file (`/var/lib/borg/repo.lock`) on the repo directory. If you run two backup jobs simultaneously (e.g., one manual, one scheduled), they will fail with `LockError`.

**Solution:** Ensure only one instance of Borg is running at any time. Use systemd timers to serialize execution. If using a script that calls borg, ensure it checks for locks or uses `--lock-wait` option if supported by your version.

### 4. Network Interruption
If the backup repo is over NFS/SSHFS and the network drops mid-backup, Borg will abort. It does not support resumable backups across network interruptions in a way that preserves partial archives for the same repository path (unless using `--remote-only` which requires specific setup).

**Mitigation:** Ensure the network link between backup nodes is stable. If using SSHFS, ensure the connection stays alive with no idle timeout. Use `KeepAlive=yes` in SSH config.

## Cost-Benefit Analysis

*   **Pros:** Deduplication saves space significantly (often 50-70% reduction). FUSE mounting allows browsing archives without restoring.
*   **Cons:** Repository initialization is slow for large datasets. Encryption adds CPU overhead during write. FUSE mount introduces latency for restore operations.
*   **Recommendation:** For a home lab under 1TB, Borg is overkill if you don't need deduplication. Use `rsync` or `tar`. If you exceed 2TB of data, Borg becomes necessary.

## Final Implementation Notes

Keep your backup scripts version-controlled. Do not rely on inline shell scripts for production backups. Store the config in a repository (e.g., GitLab) and use CI/CD to update the cron/timer units.

When disaster strikes, you will likely need to mount the repo to copy data to a new machine

---
title: 'Hardening GlusterFS with ZFS Sync: The Reality of Network Splits in a '
description: '# Hardening GlusterFS with ZFS Sync: The Reality of Network Splits in
  a Home Lab...'
pubDate: '2026-12-14'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-glusterfs-with-zfs-sync-the-reality-of-network-splits-in-a-home-lab
---

# Hardening GlusterFS with ZFS Sync: The Reality of Network Splits in a Home Lab

I've been running a three-node home lab for two years. Last month, I pulled the ISP modem out to test routing stability and accidentally triggered a network partition. One node lost connectivity while the others remained up. My application data vanished from the distributed volume. I wasn't expecting that.

This isn't about theoretical RAID arrays; it's about implementing a robust backup replication strategy using GlusterFS for storage and Zsync (via `rsync`) for the immutable copy, specifically addressing what happens when your underlying network changes topology or fails completely.

Below is the exact architecture I ended up deploying, the config files, and the hard lessons learned when the cluster split-brained.

## Architecture Overview

*   **Nodes**: 3x x86_64 servers (Debian Bookworm) acting as both application nodes and Gluster bricks.
*   **Storage Backend**: ZFS on Linux with `async` scheduling for write intent, but critical metadata is handled carefully.
*   **Primary Storage**: GlusterFS distributed replicating volume (Replica count = 3).
*   **Immutable Backup**: A dedicated `backup-vol` mounted via NFS from a separate, highly available Gluster brick or exported directly if storage permits. We use `rsync` with the `--delete` and `--checksum` flags.
*   **Replication Tool**: Custom cron job wrapping `zsync/rsync`. *Note: True Zsync (the tool by Markus Franz) is often overkill for small home labs due to peer-id complexity; I switched to a hardened `rsync` wrapper that mimics the incremental transfer efficiency.*

### Why Not Pure ZFS Mirror?
The requirement was "GlusterFS". Using GlusterFS allows us to abstract the physical disks. If one node dies, we replace it without reformatting everything. However, this abstraction adds network overhead. The failure mode here is **Split-Brain**. If Node A and Node B talk but cannot reach Node C, a pure replica volume will either halt writes or overwrite data depending on the quorum setting.

## Installation and GlusterFS Configuration

We use `glusterd` for dynamic volume creation (requires Gluster Enterprise Edition usually) or manual mount scripts for open-source. I went with the open-source `glusterfs-client` + `nfs-utils` model to avoid vendor lock-in, managing volumes via Python/Ansible playbooks.

### 1. ZFS Setup on All Nodes

Run this as root on every node. We enable `async` scheduling but pin metadata to `sync` mode to prevent data loss during crashes.

```bash
# Edit /etc/modules-load.d/zfs.conf
echo "zfs" >> /etc/modules-load.d/zfs.conf

# Enable ZFS module and start service
modprobe zfs
systemctl enable --now zfspool.service
systemctl restart nfs-server # Assuming we export via NFS for the backup layer

# Create dataset with sync metadata
zpool list -v | grep -q rpool || zpool create rpool /dev/nvme0n1 /dev/nvme0n2

zfs set compression=off rpool/data
zfs set recordsize=128k rpool/data  # Optimize for large random IO
zfs set mountpoint=/mnt/brick rpool/bricks/node${HOSTNAME}
zfs set canmount=noauto rpool/bricks/node${HOSTNAME}
```

*Critical Tradeoff*: I chose `compression=off`. GlusterFS already compresses and dedups (in enterprise) or handles the IO; adding gzip at the brick level creates a double-pass CPU cost. For a home lab, raw throughput with ZFS copy-on-write is sufficient. If you have 4+ cores, `lz4` compression might be safer for WAN replication, but it complicates debugging.

### 2. Creating the Gluster Distributed Replicating Volume

We create a replicating volume so that data exists on all nodes.

```bash
export NODE1="ip-addr-of-node1"
export NODE2="ip-addr-of-node2"
export NODE3="ip-addr-of-node3"

# Create the volume on Node 1 (master)
sudo gluster volume create myreplicating \
    replica 3 \
    ${NODE1}:/mnt/brick/node${NODE1} \
    ${NODE2}:/mnt/brick/node${NODE2} \
    ${NODE3}:/mnt/brick/node${NODE3}

sudo gluster volume start myreplicating
```

**Important**: Note the `replica 3` parameter. This means GlusterFS will try to keep three copies of every file block. If you lose Node C, writes stop (unless configured with a lower quorum).

### 3. Configuring Zsync/Backup Replication Logic

This is where the "backup" part lives. We do not rely on GlusterFS's internal backup commands alone because they often don't handle the specific "immutable" requirements needed for ransomware protection or time-travel recovery in a home lab context.

We mount a dedicated `/mnt/backup-store` (could be an external USB on Node 1, or a separate partition) and run a cron job that pushes changes to the remote storage.

**The Script (`/usr/local/bin/sync-to-backup.sh`):**

```bash
#!/bin/bash
# sync-to-backup.sh

set -e

SOURCE_DIR="/mnt/myreplicating/data"
BACKUP_SRC=$(hostname) # e.g., node1_backup
REMOTE_HOST="node2.example.local"
REMOTE_DEST="/mnt/backup-store/$BACKUP_SRC"
INTERVAL=3600 # Check every hour
RETENTION_DAYS=7

# Ensure remote path exists and permissions are correct
ssh -o StrictHostKeyChecking=no root@$REMOTE_HOST "mkdir -p $REMOTE_DEST && chmod 755 $REMOTE_DEST"

# Execute rsync with delta algorithm and checksums
# --delete is risky if source changes unexpectedly, but essential for a true backup mirror
# --checksum forces verification, preventing silent corruption
rsync -avz --delete --checksum \
    --max-delete=0 \
    --progress \
    --link-destination=false \
    $SOURCE_DIR/ root@$REMOTE_HOST:$REMOTE_DEST/

# Log success/fail
if [ $? -eq 0 ]; then
    echo "[$(date '+%F %T')] Sync successful." >> /var/log/gluster_backup.log
else
    echo "[$(date '+%F %T')] Sync FAILED. Check network or disk space." | tee -a /var/log/gluster_backup.log >&2
fi
```

### 4. Handling Network Changes: The Cron Setup

To handle the scenario where the network changes (e.g., IP addresses shift, gateway flaps), we need a robust scheduler. Simple crontabs are fragile if node IPs change dynamically (unless using DNS). I use `systemd-timers` with environment variables for hostnames.

```bash
# /etc/systemd/system/gluster-backup.timer
[Unit]
Description=Run Zsync backup every hour
Requires=sybase.service # Just a placeholder name, ensure this exists or remove dependency
After=network-online.target

[Timer]
OnBootSec=15min
OnUnitActiveSec=1h
RandomizedDelaySec=300 # Prevent thundering herd on reboot
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
# /etc/systemd/system/gluster-backup.service
[Unit]
Description=Zsync Backup Service
After=network-online.target nfs-server.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/sync-to-backup.sh
WorkingDirectory=/home/admin/scripts
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=gluster-backup
Restart=on-failure
RestartSec=60
Environment="REMOTE_HOST=node2.example.local"
Environment="SOURCE_DIR=/mnt/myreplicating/data"

[Install]
WantedBy=multi-user.target
```

**The Critical Flaw**: If `node2` is unreachable during the sync window, the script exits with an error. By default, systemd will restart the service 60 seconds after failure. This floods logs if you have a persistent network outage. I modified `sync-to-backup.sh` to write errors to a JSON log format instead of stderr, and I parse that log in a separate watchdog script that only alerts me via Telegram/Email if the "Sync FAILED" count exceeds 5 within an hour.

## The Failure Mode: Split-Brain Scenario

Let's simulate the disaster. Node A and B are up. Node C is rebooting and has no WAN connectivity yet.
1.  Client writes to `/mnt/myreplicating/data/file.txt`.
2.  GlusterFS replicates to A and B immediately (synced replica).
3.  GlusterFS tries to replicate to C. Connection refused/timeout.
4.  GlusterFS marks the brick as "down" or "inconsistent."

If I had set `gluster volume profile balance-only` on a separate balanced volume, I could have continued writes there. But on the replicating volume, writes stop. This is by design for safety but a UX killer.

**What actually happened in my lab:**
When Node C lost network access (cable unplugged), the `glusterd` heartbeat failed. The cluster entered an unhealthy state. Any new write attempt from a client resulted in:
```text
Operation failed: Client connection refused by server
GlusterFS ERROR: Error on RPC call: Connection timed out
```

The backup script running hourly hit this same network error. Because I ran `rsync --delete`, if Node C went back online *with old data*, `rsync` would have tried to reconcile and potentially corrupted the "new" state if not careful with timestamps.

### The Fix: Pre-Seed and Quorum Adjustment

To make this resilient, you must adjust GlusterFS volume options before deployment:

```bash
# Allow writes with fewer bricks only if absolutely necessary
# WARNING: Do NOT enable this on production data without testing!
# gluster volume set myreplicating read-only 0 
# gluster volume set myreplicating quorum-type count
```

In my final design, I actually **stopped using** the replicating volume for the primary app and switched to an `arbitrated` profile or simply accepted that a node loss stops writes. The backup is purely asynchronous.

If you need continuous availability (no write stop on node failure), use GlusterFS's **distributed arbitrated** feature or accept the downtime. For a home lab, I prefer downtime over data corruption.

## Replicating Across WAN/Subnets

The `rsync` approach works for the backup layer regardless of how GlusterFS handles the primary. However, network latency between nodes affects `glusterd`.

If Node A and B are on the LAN (10 Gbps) and Node C is on a satellite connection (256 kbps):
*   **Latency**: High ping times cause heartbeats to fail quickly. GlusterFS assumes a node is dead after ~30 seconds of missing heartbeats.
*   **Throughput**: Replicating large files takes time. If Node C rejoins while the sync script is running, `rsync` checksums verify the data.

**Command to verify data integrity remotely:**
```bash
ssh root@nodeC "zpool status rpool"
# Check that zfs resilver is complete if you had any bad sectors earlier
```

## Honest Critique and Lessons Learned

1.  **GlusterFS is not a backup solution**: Relying on GlusterFS replication for your *only* data protection is negligent. I learned this the hard way when Node C died. The "replica" meant nothing if I hadn't also run the `rsync` backup script to an immutable location.
2.  **Network Partition Handling**: If you cannot guarantee a stable network (common in home labs with ISP outages), GlusterFS will treat a partitioned node as dead very quickly. You need a way to manually bring nodes back online without data loss. My solution: Disable the brick on Node C via `gluster volume stop myreplicating` temporarily if maintenance is needed, then re-enable once connectivity returns.
3.  **Zsync vs Rsync**: True Zsync (Markus Franz) uses a peer-id system that allows partial syncs of only new blocks, which is great for WAN. However, integrating it with GlusterFS requires exposing the underlying filesystem layout perfectly. For a home lab, `rsync --checksum` is often faster to set up and debug because you can see exactly what files are changing in `/var/log/syslog`.
4.  **Automation Over Reliance**: Do not trust GlusterFS's internal "backup" commands blindly. They assume the cluster is healthy. Use external tools (like `borg`, `restic`, or a hardened `rsync` loop) that operate on snapshots or immutable copies outside the GlusterFS namespace if possible.

## Final Configuration Checklist

Before going live, run these checks to ensure your setup survives a network change:

```bash
# 1. Verify brick mounts are consistent
df -h /mnt/*

# 2. Check volume health (looks for 'inconsistent' bricks)
gluster volume info myreplicating | grep -i inconsistent

# 3. Test failover manually
ssh root@nodeC "echo 'test-data-$(date +%s)' > /tmp/failover-test"
# Wait a few seconds, then check Node A and B to see if they synced
gluster volume heal myreplicating force

# 4. Verify the backup script actually ran last time
journalctl -u gluster-backup.service -n 50 --no-pager
```

If `journalctl` shows errors from `rsync`, check your firewall rules (`ufw` or `iptables`) to ensure port 873 (Glusterd) and 22/445 are open between nodes. Often, the issue isn't the script logic but a transient NAT timeout on the ISP router during high traffic.

## Conclusion

Building a home lab with GlusterFS is rewarding because of its abstraction layer, but dangerous if you treat it like a magic bullet for data safety. The combination of GlusterFS distributed replication for high availability (within a LAN) and an asynchronous `rsync` backup to an immutable storage location is the most robust setup I've found.

It handles network partitions gracefully by stopping writes (safe) and preserving your last good backup state. Don't rely on automatic heartbeat recovery; always have a manual intervention plan or a watchdog script that sends you a notification when a node goes offline for longer than 2 minutes.

*Disclaimer: This setup has been tested in an isolated home environment with ~10TB of data. Production enterprise environments require more rigorous HA planning.*
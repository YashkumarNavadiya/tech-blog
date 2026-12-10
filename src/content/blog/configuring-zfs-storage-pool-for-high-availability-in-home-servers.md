---
title: 'Practical ZFS High Availability: Mirrors and Replication for Home Labs'
description: There is a persistent myth in the home server community that ZFS supports
  native high availability (HA) across multiple nodes simply by mounting the same
  d
pubDate: '2026-12-09'
author: Yash
tags:
- configuring
- zfs
- storage
- pool
slug: configuring-zfs-storage-pool-for-high-availability-in-home-servers
---

There is a persistent myth in the home server community that ZFS supports native high availability (HA) across multiple nodes simply by mounting the same dataset on both machines. It does not. Without an external cluster manager like Pacemaker and Corosync, or a shared storage backend like Ceph, attempting to write to the same ZFS pool from two physical nodes will result in immediate data corruption due to lock file conflicts (`.zfs/snapshot` locks) and metadata desynchronization.

For a home lab environment, true HA means ensuring that if one node dies, your data remains accessible. The only robust way to achieve this with standard ZFS is a **Local Mirror** combined with **Asynchronous Replication**. This post outlines the implementation of that topology, the exact configuration required, and the failure modes you must plan for.

## Topology and Hardware Constraints

We are assuming a two-node setup (Node A and Node B), each with its own boot drive and storage pool.
*   **Node A:** 4x 2TB NVMe SSDs.
*   **Node B:** 4x 2TB NVMe SSDs.
*   **Network:** Gigabit Ethernet, preferably bonded or separate NICs for replication traffic.

**Constraint:** Do not attempt to share storage via NFS/iSCSI and run ZFS on top of it without a cluster manager. The overhead of locking metadata writes across network latency is unacceptable for ZFS integrity checks. We will use `zfs send/recv` over SSH or a dedicated network interface.

## Step 1: Creating the Local Redundant Pools

On each node, we create a mirror pool. This protects against single-disk failure on that specific machine.

**Node A (Primary):**
```bash
# Ensure disk labels are cleared first
zpool destroy pool1 || true
zpool create -o ashift=128 -o atime=off -o compression=lz4 \
    pool1 mirror /dev/nvme0n1 /dev/nvme0n2 \
    mirror /dev/nvme0n3 /dev/nvme0n4

# Create root dataset with encryption disabled for simplicity (use fstrm or keyfile in prod)
zfs create -p pool1/root
zfs set mountpoint=/pool1 pool1/root

# Enable snapshots and scrubbing automatically
zfs set auto-snapshot=on pool1/root
```

**Node B (Secondary):**
Identical configuration.
```bash
zpool create -o ashift=128 -o atime=off -o compression=lz4 \
    pool1 mirror /dev/nvme0n1 /dev/nvme0n2 \
    mirror /dev/nvme0n3 /dev/nvme0n4

zfs create -p pool1/root
zfs set mountpoint=/pool1 pool1/root
```

**Tradeoff:** This setup gives you redundancy against hardware failure *on a single node*. It does not protect against total site failure (e.g., fire, flood). That requires replication.

## Step 2: Configuring Asynchronous Replication

We will use `zfs send` and `zfs recv` to replicate data from Node A to Node B. This is the core of our HA strategy. If Node A dies, we can restore Node B from its local mirror or from a backup snapshot stream.

**1. Create the Replication Dataset (on Node B)**
On Node B, create a dataset specifically for receiving streams. Do not mount this yet; keep it in `mountpoint=none` to avoid locking issues during replication.
```bash
# On Node B
zfs create pool1/root@replica
zfs set mountpoint=none pool1/root@replica
```

**2. The Replication Script (On Node A)**
We need a script that sends incremental snapshots periodically. Do not rely on manual commands; automate this via cron or systemd timer.

`/usr/local/bin/zfs-replicate.sh`
```bash
#!/bin/bash

SOURCE_NODE="192.168.1.10"
TARGET_NODE="192.168.1.11"
SSH_KEY="/root/.ssh/id_rsa"
RECV_DATASET="pool1/root@replica"

# Create a fresh snapshot on source if one doesn't exist recently
ZFS_SNAPSHOT="pool1/root@latest"
SNAP_DATE=$(date +%Y-%m-%d-%H)

# Force a new incremental stream from the most recent snapshot
zfs send -i $ZFS_SNAPSHOT pool1/root | ssh root@$TARGET_NODE "zfs recv $RECV_DATASET"

# Cleanup old snapshots older than 24 hours to save space
zfs list -t snapshot -H -o name,creation | grep "^pool1/root@latest" | awk '{print $1}'
```

**Configuration Note:** I set `auto-snapshot=on` earlier. However, ZFS does not auto-snapshots by default on modern versions without the `zfs-auto-snapshot` package or manual cron jobs. For production, use `zfs-auto-snapshot`.

**Critical Failure Mode:** If Node A crashes while a stream is in progress, the stream breaks. You must handle this in your script by checking exit status.
```bash
if [ $? -ne 0 ]; then
    echo "Replication failed. Check network and ssh keys."
    # Log to /var/log/zfs-replication.log
fi
```

## Step 3: Handling Failover and Restoration

When Node A fails, you have two recovery paths.

**Path A: Restore from Local Mirror (Node B)**
If the failure was disk corruption on Node A, but Node B is intact, simply reattach the pool on a replacement machine or bring back Node A's boot drive to Node B.

**Path B: Restore from Replica**
If you want to rebuild Node A using Node B's replica data (assuming Node B has an up-to-date stream):

1.  On Node A (new hardware), import the pool in degraded mode if needed.
2.  Mount the `root` dataset.
3.  Use `zfs send` from Node B to restore:
    ```bash
    # On Node A (new)
    zfs send -i pool1/root@latest pool1/root | \
        ssh root@192.168.1.11 "zfs recv pool1/root"
    ```

**Critique of this design:** This is asynchronous. You will lose data from the last replication interval (e.g., 30 minutes). True synchronous HA requires shared storage, which we ruled out due to lock contention. Accepting RPO (Recovery Point Objective) of ~30 minutes is the standard tradeoff for home labs.

## Step 4: Monitoring and Diagnostics

You cannot manage ZFS without monitoring. I use `zpool status -v` via SSH.

**Automated Health Check Script:**
```bash
#!/bin/bash
NODE="192.168.1.10"
LOG="/var/log/zfs-health.log"

echo "=== $(date) ===" >> $LOG

# Check for errors
zpool status -v | grep -i error >> $LOG || echo "No errors found" >> $LOG

# Check ARC usage (critical for performance tuning)
arc_summary=$(zdb <(zfs list -H -o name,used,avail)) 
echo "ARC Summary:" >> $LOG
```

**Failure Mode: Scrub Errors.**
If a scrub returns `IO error`, the filesystem is compromised. Do not ignore this.
```bash
# Check for scrub errors
zpool status | grep -E "scrub|error"
```
If you see `IO error` on a mirror, ZFS has already marked the bad vdev as offline. You must replace the disk immediately:
```bash
zpool replace pool1 /dev/sdX new_disk_id
```

## Honest Critique of the Design Choices

**1. Why not Shared Storage?**
Many guides suggest mounting an NFS share and running ZFS on top of it for HA. This is a bad idea. ZFS expects to manage its own metadata locks. If Node A writes a block while Node B writes the same block, one write will overwrite the other silently or corrupt the checksum tree. You lose data integrity without realizing it until you scrub.

**2. Why not `zfs send` over SSH?**
SSH is slow for large streams. I recommend using `rsync` only if you are doing file-level sync (not ZFS). For block-level, use a direct network interface or `zfs send` with `-i` to minimize bandwidth usage. However, SSH encryption adds latency. If replication traffic saturates the link, Node A will lag behind. I recommend dedicating 1 Gbps of bandwidth solely for replication traffic and throttling it if necessary (`ssh -o Compression=no`).

**3. Why not TrueNAS Scale Cluster?**
TrueNAS Scale supports clustering with `zfs` pools mirrored across nodes using a shared storage backend or specific cluster software. It is enterprise-grade but requires significant licensing and hardware. For home servers, the cost of hardware (NVMe drives) outweighs the cost of the license. I chose open-source replication scripts over proprietary cluster software to maintain control over the code and avoid vendor lock-in.

**4. The "ZFS HA" Misconception.**
If you see a blog post claiming ZFS supports multi-node HA without mentioning `zfs send/recv` or external clustering, it is lying. ZFS is a filesystem, not a cluster manager. It relies on the OS for locking. If your kernel panics or the network partitions, ZFS will detect corruption via checksums, but it cannot prevent split-brain writes across unmanaged nodes.

## Final Implementation Checklist

1.  **Hardware:** Ensure Node A and Node B are physically separated (different UPS, different power circuits).
2.  **Configuration:** Use `mirror` for local redundancy, not `raidz`. RAIDZ is slower for random I/O and harder to rebuild on-the-fly without

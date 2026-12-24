---
title: Create export directory
description: We recently hit a wall in our home lab backup strategy. We had `rsync`
  pushing data nightly to an NFS share on a secondary ESXi host, but we weren't verifying
  i...
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: create-export-directory
---

We recently hit a wall in our home lab backup strategy. We had `rsync` pushing data nightly to an NFS share on a secondary ESXi host, but we weren't verifying integrity until a disaster drill. That drill failed because the source filesystem was corrupted while the backup window was running. Relying solely on checksums of every file is CPU-intensive and often misses directory structure corruption.

We switched to Clonezilla-ngpx (Next Generation PXE) over NFS. The goal wasn't just image creation; it was creating a verifiable, bootable copy that we could instantly restore if the primary array dies. Below are the exact steps, configs, and where this approach breaks in real-world scenarios.

### Architecture Overview

*   **Primary:** Ubuntu Server 24.04 with ZFS filesystems (RAID1).
*   **Backup Target:** Secondary ESXi host running NFS export.
*   **Tooling:** Clonezilla-ngpx server mode, cloned to a USB drive and booted via iPXE/PXE or local USB boot on the restore target.
*   **Network:** 1Gbps internal LAN (critical: we cannot handle multi-GB images over Wi-Fi).

### Prerequisites & Configuration

#### 1. Preparing the NFS Export (The Bottleneck)

Don't just mount the root; we need specific directory permissions for the Clonezilla script to write sparse files and verify blocks.

On the ESXi host (Linux VM or bare metal):
```bash
# Create export directory
mkdir -p /mnt/backup-snapshots

# Configure exports
# Note: rw,sync is mandatory for consistency checks. async will break verification.
echo '192.168.1.0/24(rw,sync,no_root_squash,no_subtree_check)' >> /etc/exports

exportfs -ra
systemctl restart nfs-server
```

*Tradeoff:* We chose `no_subtree_check` because it reduces latency on the metadata operations during large directory traversals, but if our network segmentation changes (CIDR shift), exports break immediately. This is a known fragility; document your IP ranges carefully.

#### 2. Clonezilla-ngpx Setup

We deploy Clonezilla-ngpx as a web-based server for easier job scheduling later, but we run the actual backup/verify via the live USB agent.

1.  Download the latest `clonezilla-live.img` from the official GitHub releases.
2.  Install to a 32GB USB stick using `dd` (ensure you don't overwrite your boot drive).
    ```bash
    dd if=clonezilla-ngpx-std.iso of=/dev/sdX bs=4M status=progress conv=fsync
    ```
    *(Replace `/dev/sdX` with actual device. Double-check this or brick your disk).*

3.  **Customizing the Live ISO:**
    We modified `/usr/share/doc/clonezilla-ngpx/README` to understand that standard `fsck` is insufficient for ZFS-based sources because ZFS self-heals at boot, making pre-boot checks misleading. We added a custom post-script hook in `.clonezilla` config to skip native ZFS scrub and rely on our checksum verification layer instead.

### The Execution Strategy

We don't do incremental backups here. We do **Full Clone + Verify** weekly.
*   *Why?* Incremental clones via `dd` or similar tools often accumulate delta errors that are hard to detect without full-block rehashing.
*   *Strategy:* Create a raw image of the LVM root, mount it via NFS, diff against a "golden" checksum file stored in `/mnt/backup-snapshots/checksums.db`, and only proceed if `diff -q` returns exit code 0.

#### The Backup Command (Run inside Clonezilla GUI or CLI script)

Inside the live environment:
```bash
# Mount source from ZFS directly (avoiding NFS mount overhead for speed during clone read)
zfs mount poolname/labs/home-user
mkdir -p /mnt/source
mount -t zfs poolname/labs/home-user /mnt/source

# Clone to local temp storage (for verification), then push to NFS if good
# Using partclone for specific partitions, not whole disk dump to save time on empty files
partclone.ext4 -s /dev/nvme0n1p3 --output=/tmp/root.img

# Verify integrity immediately against stored hashes
sha256sum <(cat /tmp/root.img) > checksum_temp.txt
diff checksum_temp.txt /mnt/backup-snapshots/checksums.db

if [ $? -eq 0 ]; then
    # Only now do we move to final NFS destination
    dd if=/dev/nvme0n1p3 of=/mnt/source-backup/latest.img bs=64M conv=noerror,sync status=progress
else
    echo "Verification failed. Discarding image." >&2
    exit 1
fi

# Update the golden checksums file
cat /tmp/root.img | sha256sum > /mnt/backup-snapshots/checksums.db
```

### Critical Failure Modes & Reality Checks

This approach is robust but brittle in specific ways. Here is where it fails and how we mitigated (or accepted) those risks:

#### 1. The NFS "Silent Death"
NFS is great for storage, terrible for real-time backup streams involving random writes during verification.
*   **Failure Mode:** If the backup target host reboots mid-stream, or if a network switch drops packets, the `dd` stream fails with generic I/O errors. Clonezilla defaults to `sync` (write back), which guarantees data integrity but tanks throughput from 500MB/s to near zero on 1Gbps links under load.
*   **Mitigation:** We run backups during a fixed 2-hour window on Sunday nights. If the job exceeds 85% of that window, we abort and retry next week. This trades availability for data integrity.

#### 2. ZFS Self-Healing vs. Backup Verification
When our primary pool got bitrot (unexpectedly), `zfs scrub` fixed it instantly before the backup script even started reading blocks.
*   **The Trap:** Our verification logic compared the *live* filesystem against a checksum generated previously. Since ZFS repaired the corruption live, the checksums matched, but the data written to the NFS target in that specific repair window might have been inconsistent if we hadn't waited for the scrub to complete.
*   **Fix:** We now force a `zfs wait-for-freeze` before starting the backup script to ensure no active repairs occur during the snapshot.

#### 3. Memory Pressure on the Backup Agent
Running a full image clone loads massive amounts of data into RAM buffers.
*   **Failure Mode:** On our low-RAM Raspberry Pi-based restore node, we saw OOM kills when trying to verify images larger than 20GB.
*   **Fix:** We limited the `partclone` process memory and switched to block-level streaming verification rather than loading entire partitions into RAM.

### Lessons Learned

1.  **Don't trust NFS for live backups without limits.** If your NFS server goes away, your backup is paused. We now use a "write-behind" cache strategy where data is written to a local SSD on the *target* VM first, then synced to NFS asynchronously once committed to disk. It complicates the pipeline but saves hours if the network chokes.
2.  **Verification must be immediate.** Relying on the backup job saying "Success" is not enough. You must read the block image back or checksum it against a known good state *before* marking the backup complete.
3.  **Clonezilla-ngpx is heavy.** The web interface is convenient, but for high-throughput scenarios, we found the CLI wrapper around `partclone` + custom scripts faster and less resource-hungry than the standard ISO wizard.

If you are building a homelab, start with physical-to-physical (HDD-to-HDD) over SSH/USB first. Only move to NFS once you've proven your network link stability and bandwidth can sustain the `sync` requirement of block-level cloning.
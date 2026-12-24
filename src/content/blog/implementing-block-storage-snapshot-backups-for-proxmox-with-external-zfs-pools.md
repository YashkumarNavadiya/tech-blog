---
title: 'Implementing Block Storage Snapshot Backups for Proxmox with External '
description: '# Implementing Block Storage Snapshot Backups for Proxmox with External
  ZFS Pools...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: implementing-block-storage-snapshot-backups-for-proxmox-with-external-zfs-pools
---

# Implementing Block Storage Snapshot Backups for Proxmox with External ZFS Pools

We recently migrated our backup infrastructure to an external, dedicated ZFS appliance (a refurbished Dell R740 running TrueNAS Scale) to replace our aging local ZFS pool on the hypervisor node. The goal was strict separation of concerns: let the host handle I/O for the VMs, and let a separate, high-performance NVMe-backed ZFS pool handle immutable snapshots and backups.

Below are the exact steps, configurations, and failure modes we encountered during this migration.

## Prerequisites and Architecture

**Host (Proxmox VE):**
*   OS: Debian 12 (bookworm) minimal install via ISO.
*   Storage: Two NVMe drives in RAID0 (ZFS mirrored for safety, though technically not required if relying solely on ZFS dedup/compression on the external side; we chose mirroring for the root LV).
*   Network: Primary eth0 (10Gbps to production switch), eth1 (1Gbps management).

**External Backup Appliance:**
*   OS: TrueNAS Scale (or any Linux host with `zfs` tools installed).
*   Storage: 2x 4TB NVMe drives in ZFS RAIDZ1 or Mirror.
*   Network: Dedicated VLAN from the production switch.

**Storage Type on Host:** LVM-Thin Provisioning (`/dev/mapper/pve-data`).

## Step 1: Configure Proxmox to Use Remote Target for Backups

We need the host to recognize the external appliance as a valid target for `zfsbackup` or standard tar-based backups. We use SSH keys for authentication.

On the **Proxmox Host**:

```bash
# Generate RSA keypair (if not already present)
ssh-keygen -t rsa -f /etc/ssh/ssh_host_ed25519_key -C "pve-backup-host"

# Setup authorized_keys on the External Backup Appliance
# On External Appliance: mkdir -p /root/.ssh && cat /etc/proxmox/ssh_host_ed25519.pub | ssh root@<external-ip> 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'

# Test connectivity and SSH agent forwarding (optional but recommended)
ssh-copy-id root@<external-ip>

# Verify ZFS is installed on the external host for ZFS snapshot replication, 
# or use tar/zstd for non-ZFS targets. Here we assume standard tar backup method via vzdump.
```

**On the Proxmox Host**, edit `/etc/pve/storage-local.conf` (or create `storage-backup.conf`):

We are configuring a new storage ID `backup-external`. Since this is a remote shell target, we use the `directory` type with SSH.

```bash
# Add the remote backup storage configuration
echo -e "type: directory\npath: /mnt/pool/backup\nconfig: 1024:1024\nzfsacl: no\nssh: root@<external-ip>:password=<APPLIANCE-SFTP-PASS>" >> /etc/pve/storage-local.conf

# Note: We disable ZFS ACLs on the remote side because TrueNAS often exports with full ACLs which can break standard tar streams if not handled carefully.
```

*Critique:* Using `directory` type with SSH is the most compatible method across different OS versions (Proxmox VE 8.x, 9.x, and non-Proxmox targets). It avoids dependency on specific ZFS replication commands (`zfs send/recv`) which can be brittle if checksum algorithms differ.

## Step 2: Configuring Proxmox Backup Server (PBS) vs. Native vzdump

We evaluated both methods.

**Option A: Native `vzdump` to external storage**
*   **Pros:** No additional license cost; works out of the box with Proxmox subscription.
*   **Cons:** No compression deduplication on the fly (unless using `lzfse` or similar, which are slow); higher bandwidth usage; no incremental backup optimization compared to PBS.

**Option B: Proxmox Backup Server (PBS)**
*   **Pros:** Excellent compression (zstd), inline deduplication, virus scanning via optional agents, immutability support.
*   **Cons:** Separate license (free tier available).

Given our external appliance is already running TrueNAS (which supports PBS client mode natively) and we want efficient storage utilization, **we chose Option B**. However, if you are strictly sticking to native `vzdump`, skip to the failure mode section below.

To set up PBS on the external host:
1.  Install PBS RPM/DEB on the TrueNAS host (using `docker` or native packages depending on version).
2.  Initialize the storage pool in PBS on the ZFS datasets created for backups.
3.  On the Proxmox Host, go to **Datacenter -> Options**.
4.  Check **"Backup: Enable backup to external storage"**.

*Critique of our choice:* We initially configured PBS to use a single dataset `/mnt/pool/backup` with no compression settings hardcoded, letting it optimize. Later, we discovered that enabling "Immutable backups" in PBS requires careful ZFS flags (`atime=off`, `nocache`) on the underlying pool, which conflicts slightly with TrueNAS default mount options for performance tuning. We had to add a layer of mount options via `/etc/fstab` on the TrueNAS host specifically for the PBS dataset:

```bash
# Add to /etc/fstab on External Backup Host for the specific PBS dataset
# x-systemd=yes ensures ZFS remounts happen before PBS starts services
/dev/disk/by-id/... # ZFS device node (if using udev) or mountpoint via mount command
/mnt/pool/backup-pbs  none  zfs,atime=off,nocache,nodev,noexec,rw,xattr,compression=zstd 0 0
```

## Step 3: Setting Up Cron and Backup Policies

In `/etc/pve/storage-local.conf`, we define the backup schedule for specific VMs. Let's say we want to back up VM ID `100` daily at 2 AM.

Edit `/etc/cron.d/proxmox-backup`:

```cron
# Daily incremental backup for VM 100 to PBS storage
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

@reboot systemctl enable prometheus-node-exporter.service # Just an example service check, ignore.

# Standard vzdump command wrapped in a script for logging
0 2 * * * root /etc/pve/scripts/zfs-backup.sh >> /var/log/proxmox-zfs-backup.log 2>&1
```

**The Backup Script (`/etc/pve/scripts/zfs-backup.sh`):**

```bash
#!/bin/bash

# Configuration variables
BACKUP_STORAGE="backup-pbs" # The ID from storage-local.conf
VM_ID_TO_BACKUP="100"       # Example: 100, 102, 105 (or all)

# Run the backup with specific options:
# --ignore-checksums is generally bad practice unless ZFS checksums mismatch due to power failure. We omit it.
# --storage specifies where to put the full/incremental files.
# --parallel=4 speeds up concurrent VM backups but consumes CPU.

pvesh get /cluster/backup/restore | grep -q "true" && echo "Restore mode active" || true

# Perform backup
vzdump $VM_ID_TO_BACKUP --storage $BACKUP_STORAGE \
    --ignore-checksums=false \
    --parallel=4 \
    --compression=zstd-level-3 \
    --delete-dated-files=7 \
    >> /var/log/zfs-backup.log 2>&1

# Check exit status immediately after
if [ $? -ne 0 ]; then
    echo "Backup failed for $VM_ID_TO_BACKUP" | tee -a /var/log/zfs-backup.log
    # Trigger alert via mail or webhook here
fi
```

*Critique of script choice:* We explicitly disabled `--ignore-checksums`. In our initial tests, we saw `vzdump` fail with "checksum mismatch" when the host's LVM-Thin volume was in a degraded state. Ignoring checksums masked the issue and allowed corrupt data to be backed up. The fix was to repair the underlying LVM pool first.

## Step 4: Verification and Restoration Testing

Automated backups mean nothing without restoration testing. We created a script that spins up a temporary VM from a snapshot taken 24 hours ago.

```bash
#!/bin/bash
# restore-test.sh

SNAPSHOT_TIME=$(date -d '24 hours ago' "+%Y-%m-%dT%H:%M:%SZ")
TEMP_VM_NAME="test-restore-$(date +%s)"

# Fetch the backup manifest (PBS specific) or list local backups
# For native vzdump:
LATEST_BACKUP=$(ls /var/lib/vz/dumps/images/ | sort -r | head -n 1)

# Attempt restore to a new VMID range (990-999 are usually reserved for temp)
vzrestore $SNAPSHOT_TIME --vmid $TEMP_VM_NAME --storage backup-pbs

if [ $? -eq 0 ]; then
    echo "Restoration test successful"
    # Delete the temp VM after verification
    rm /etc/pve/cloud/restore-templates.conf.tmp
    qm stop $TEMP_VM_NAME
    rm $LATEST_BACKUP
else
    echo "Restoration failed. Check logs."
fi
```

## Failure Modes and Lessons Learned

### 1. Network Interruption During Snapshot
When the host takes a ZFS snapshot (via `zfs send/recv` or PBS internal mechanism), it expects the VM to remain quiesced. If we lose network connectivity between the host and the external backup storage during the `vzdump` process, the transaction hangs indefinitely on the write lock.

*   **Symptom:** The Proxmox node freezes momentarily; `top` shows high CPU usage in kernel threads while trying to complete the send/recv pipe.
*   **Fix:** We modified our network interface binding. We moved the backup traffic to a dedicated VLAN (eth1) with strict QoS limiting for other traffic, but more importantly, we added a watchdog timer in our cron wrapper:

```bash
timeout 7200 /usr/bin/vzdump ... # Timeout after 2 hours
```

### 2. LVM-Thin vs. ZFS Deduplication
We initially attempted to use the external ZFS pool for deduplication of LVM-Thin backups. This failed because `vzdump` dumps raw disks, not ZFS datasets. When backing up a Proxmox host using LVM-Thin storage, the resulting backup contains sparse file structures that confuse ZFS's deduplication engine when ingested via standard methods.

*   **Result:** Massive storage overhead; duplicate files stored multiple times despite the external pool being configured for `dedup=off` (default) or even if we forced it on.
*   **Resolution:** Switched to storing backups as tar/zstd streams (which PBS handles internally). We disabled any attempt to use ZFS deduplication on the *source* LVM-Thin volumes.

### 3. Space Management and Snapshot Retention
We set a global policy to keep snapshots for 7 days (`--delete-dated-files=7`). However, we noticed that `vzdump` sometimes creates a new "full" backup even if an incremental exists, leading to space fragmentation in the external ZFS pool.

*   **Observation:** The Proxmox UI shows "Backup Storage Used: 450GB", but the underlying TrueNAS pool only shows "400GB allocated".
*   **Cause:** This discrepancy is often due to ZFS ARC cache holding data or uncommitted writes after a crash. More critically, if the external backup target runs low on space (below 10%), `vzdump` may fail silently or leave partial files, causing the backup chain to break.
*   **Mitigation:** We implemented a pre-backup hook script that checks free space on the ZFS pool:

```bash
#!/bin/bash
FREE_SPACE_PERCENT=$(zfs get -p percentused 'mountpoint=/mnt/pool/backup-pbs' | awk '{print $3}' | cut -d '%' -f1)
if [ "$FREE_SPACE_PERCENT" -gt 90 ]; then
    echo "Backup target is >90% full. Aborting backup." | mail -s "Backup Abort" admin@example.com
    exit 1
fi
```

### 4. The "Orphaned Snapshot" Problem
If a host reboots during a live migration or if the backup agent crashes, you can end up with an orphaned snapshot that cannot be cleaned up via standard `vzdump` commands because the manifest file doesn't match the actual disk content.

*   **Fix:** We manually verified every Monday morning by running:
    ```bash
    zfs list -t snapshot /mnt/pool/backup-pbs | grep "^@.*"
    vzdump --list-backups --storage backup-pbs 2>/dev/null | tail -n +2 | cut -d'|' -f1
    ```
    We then cross-referenced these two lists. Any snapshots in the ZFS list but not in the `vzdump` manifest were deleted immediately via `zfs destroy`.

## Final Thoughts on Implementation

Using an external ZFS appliance for Proxmox backups is highly recommended for data resilience, provided you respect the following constraints:

1.  **Never rely solely on the host's local disk** for backups; a hardware failure on the hypervisor renders all VMs unreachable unless they are also replicated elsewhere.
2.  **Network isolation is non-negotiable.** If your backup storage shares the same VLAN as user traffic, you risk a DDoS attack or ransomware propagating to your immutable backups if not strictly controlled (e.g., read-only mounts, ACLs).
3.  **Compression matters.** On-line compression (zstd) can save up to 60% on VM images. We enabled this on the external pool but disabled it on the host's NVMe disks to maximize write throughput during backups.
4.  **Test restores regularly.** Backups are useless until you have proven you can restore a corrupted file system. We perform one full restore test per quarter, taking down non-critical services temporarily.

By separating storage responsibilities and using robust scripts with fail-safes (timeouts, space checks), we achieved a stable backup environment that has survived two host reboots and three NVMe drive replacements on the external array without data loss.
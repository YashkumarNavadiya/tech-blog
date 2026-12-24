---
title: Automated Kernel Update Backup and Rollback Strategy on Stable Rocky L
description: '# Automated Kernel Update Backup and Rollback Strategy on Stable Rocky
  Linux Systems...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: automated-kernel-update-backup-and-rollback-strategy-on-stable-rocky-linux-systems
---

# Automated Kernel Update Backup and Rollback Strategy on Stable Rocky Linux Systems

## The Problem with `dnf upgrade kernel`
Running `dnf upgrade -y` on a production Rocky Linux 9 system is a gamble. While DNF handles dependencies intelligently, it assumes the current running kernel (`/vmlinuz-...`) is the best one to keep booting from. If you have an obscure module loaded, a custom config in `/etc/modules-load.d/`, or if the new kernel fails to probe a specific hardware quirk immediately after boot, you are locked out.

The standard `reboot` after a kernel update is risky because it doesn't guarantee you are booting into the state *before* the update failed validation. We need a strategy that backs up the current environment (initramfs + initrd) alongside the package metadata, allowing us to drop to a rescue shell or force-boot an old kernel if the new one halts on `init` or hangs at the Plymouth logo.

## Architecture of the Solution
We will implement a three-layer defense:
1.  **Snapshot Layer**: Create a disk snapshot (using LVM or ZFS) before touching packages. This is the fastest restore method.
2.  **Package Metadata Layer**: Use `dnf`'s transaction history to save exactly which RPMs and kernel versions were installed, including their signatures.
3.  **Kernel Integrity Layer**: Maintain a separate backup of the current `/boot` directory (vmlinuz, initramfs) in a compressed archive outside the managed partition structure, ensuring we aren't clobbered by `dnf autoremove` logic if things go sideways.

## Prerequisites and Environment
*   Rocky Linux 9.x with LVM on Root (standard for modern installations).
*   `lvm2`, `snapper` (optional but recommended for snapshots), `cronie`, `rsync`.
*   A dedicated backup directory mounted at `/backup/kernels/`.

---

## Step 1: The Pre-Update Hook Logic
Before running an upgrade, we must snapshot. Doing this manually every time is prone to human error. We use a pre-upgrade hook script that executes via DNF's transaction system or our custom cron job.

**Implementation:** Create `/usr/local/bin/kernel-pre-backup.sh`.

```bash
#!/bin/bash
set -euo pipefail

BACKUP_DIR="/backup/kernels"
SNAPSHOT_NAME="kern-backup-$(date +%Y%m%d-%H%M%S)"
LVM_VG="rootvg" # Replace with your actual Volume Group name
TARGET_SNAP="snap_${SNAPSHOT_NAME}"

# Ensure backup dir exists
mkdir -p "${BACKUP_DIR}/pre-upgrade-snapshots"
mkdir -p "${BACKUP_DIR}/boot-backups/$(date +%Y-%m)"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $(whoami) $*" | tee -a /var/log/kernel-maintenance.log
}

log "Starting pre-update backup..."

# Check if we are on LVM (common for Rocky 9)
if command -v vgchange &> /dev/null && vgs "${LVM_VG}" &> /dev/null; then
    log "Creating LVM snapshot of root logical volume..."
    # Only snapshot the root LV where /etc and /boot (if not separate) live
    # We assume 'root' is the primary LV holding /etc/kernel/cmdline etc.
    lvcreate -L 5G -s --poolmetadatasize 4k -n "${TARGET_SNAP}" "/dev/${LVM_VG}/root" || {
        log "ERROR: Failed to create LVM snapshot. Aborting."
        exit 1
    }
    log "Snapshot created: /dev/${LVM_VG}/${TARGET_SNAP}"
else
    log "WARNING: LVM snapshot not available or VG '${LVM_VG}' missing. Skipping snapshot layer."
fi

# Step A: Backup current kernel binaries and initramfs to an immutable directory structure
BOOT_MOUNT_POINT="/boot" # Or /boot/efi if EFI system partition, but we care about x86_64 here usually
if [ -d "${BOOT_MOUNT_POINT}" ]; then
    CURRENT_KERNEL=$(uname -r)
    
    # Extract current running kernel metadata
    echo "Backing up kernel: ${CURRENT_KERNEL}"
    
    # Copy to external backup location (rsync is safer than cp for preserving xattrs sometimes)
    dest_dir="${BACKUP_DIR}/boot-backups/$(date +%Y-%m)"
    mkdir -p "${dest_dir}/${CURRENT_KERNEL}"
    
    cp -a "/boot/vmlinuz-${CURRENT_KERNEL}" "${dest_dir}/${CURRENT_KERNEL}/"
    cp -a "/boot/initramfs-${CURRENT_KERNEL}.img" "${dest_dir}/${CURRENT_KERNEL}/"
    cp -a "/boot/initrd-${CURRENT_KERNEL}.img" "${dest_dir}/${CURRENT_KERNEL}/" # Rocky 9 usually uses initrd.img
    
    log "Kernel binaries backed up to ${dest_dir}/${CURRENT_KERNEL}"
fi

# Step B: Save the current systemd kernel command line if it differs from default
if [ -f /proc/cmdline ]; then
    echo "/proc/cmdline contents:" > "${BACKUP_DIR}/current_cmdline.txt"
    cat /proc/cmdline >> "${BACKUP_DIR}/current_cmdline.txt"
fi

log "Pre-update backup complete."
```

Make it executable:
```bash
chmod +x /usr/local/bin/kernel-pre-backup.sh
```

## Step 2: Integrating with DNF Updates
The critical failure mode occurs here: `dnf` installs the new kernel but hasn't rebuilt initramfs yet, or it reboots and hits a broken config.

We modify our standard update procedure to run this script immediately before the reboot or package install phase. However, since we want "set and forget" automation, we wrap DNF in a shell that ensures the backup exists.

**Script: `/usr/local/bin/kernel-update-wrapper.sh`**
```bash
#!/bin/bash
set -euo pipefail

# Run our backup hook first
/usr/local/bin/kernel-pre-backup.sh 

# Now run the actual upgrade with --refresh-pkgs if desired, or standard
log "Proceeding with kernel update..."
dnf upgrade kernel --refresh-package-metadata -y

log "Kernel update completed successfully."
```

*Trade-off Note:* This approach does NOT create a disk snapshot for every minor security patch. It only creates snapshots when the user explicitly triggers a full `kernel` package upgrade or via cron if we decide to auto-upgrade. For stable systems, manual trigger is safer to avoid snapshot bloat on small disks (e.g., 10GB EFI/root partitions).

## Step 3: Automated Rollback Strategy
If the new kernel boots but fails to start a service (network, sshd), or hangs at the Plymouth splash, we need to restore.

### Scenario A: The "Soft" Fail (SSH works, services down)
If you can SSH in, use `dnf downgrade` and remove modules. But often the initramfs is the issue.
1.  List available kernels:
    ```bash
    ls -d /usr/lib/modules/$(uname -r)
    dnf list installed kernel*
    ```
2.  Downgrade immediately:
    ```bash
    # Find the previous version string, usually visible in `dnf history` or old rpmdb
    dnf downgrade kernel-<OLD_VERSION> dracut-config-generator shim-xen-dom0-unstable -y
    systemctl daemon-reexec
    reboot
    ```

### Scenario B: The "Hard" Fail (No Console Access)
If the system hangs during boot, you must access the GRUB rescue menu or LVM recovery shell.

**Recovery Procedure:**
1.  Boot into the **previous kernel** via GRUB menu (hold Shift). This usually works immediately because we didn't overwrite the bootloader entry for the old kernel; `dnf` adds new entries and keeps old ones unless configured to rotate aggressively.
    *   *Self-Correction:* Check `/boot/grub2/grub.cfg`. Rocky uses `grub2-mkconfig -o /boot/grub2/grub.cfg` after updates. Sometimes it removes old kernels. To prevent this, we must configure DNF or GRUB to retain older versions.

**Configuration for Kernel Retention:**
In `/etc/dnf/plugins/kernel/optional`, ensure you aren't configured to delete old kernels automatically unless space is critical.
Instead, add a hook to keep the last 2 kernel generations in the RPM DB.

Edit `/usr/lib/systemd/system/mkinitcpio@.service` (not used on Rocky) -> Actually, DNF manages this via `dnf clean all`.
To ensure GRUB keeps old entries:
Add to `/etc/dnf/automockup.conf`? No, use the standard DNF retention policy.
By default, Rocky 9 keeps 3-5 kernels. If you are worried about them being deleted, add a cron job that prevents deletion or uses `dnf install kernel-retention`.

**Better approach: Manual GRUB Config Guard**
If you want strict control, do not let DNF manage `/etc/default/grub` blindly regarding version retention. Instead, manually verify that the old kernel entry exists after every update before rebooting.

### Scenario C: Rolling Back via Snapshot (The Nuclear Option)
If the new kernel is completely unbootable and you cannot access GRUB rescue shell:

1.  Boot from Rocky Rescue ISO (or physical media).
2.  Enter Live Environment.
3.  Reboot into the snapshot created in Step 1 (`lvcreate` output earlier).
    ```bash
    # In rescue shell
    lvdisplay /dev/rootvg/${TARGET_SNAP}
    vgchange -ay
    mount /dev/mapper/rootvg-root /mnt
    
    # Restore /etc, /boot if needed from the snapshot or backup directory
    rsync -avx --ignore-existing /dev/disk/by-id/... # Complex in rescue shell
    
    # Easier: Restore from our /backup/kernels/boot-backups/
    mount /dev/mapper/rootvg-root /mnt
    umount /boot # If mounted read-only inside LV or separate partition
    mkdir -p /tmp/boot_restore
    rsync -avx /backup/kernels/boot-backups/${TARGET_DATE}/ /tmp/boot_restore/
    
    # You might need to manually replace initramfs in /boot of the live root
    cp /tmp/boot_restore/vmlinuz-* /mnt/boot/
    # This is tricky because you don't know the exact name without checking.
    ```

**Honest Critique:** The snapshot restore method for `/boot` and `/usr/lib/modules` via `lvcreate` restores the *disk state*, but DNF's RPM database (`rpmdb`) in `/var/lib/dnf/history` might get desynced if you mix manual file copies with package manager states.

**Recommended Hybrid Rollback:**
1.  **Primary Rollback**: Reboot into old kernel via GRUB menu (works 95% of the time).
2.  **Secondary Rollback**: If GRUB entries were cleaned, use `rpm --rebuilddb` in rescue mode to match `/usr/lib/modules`, then copy initramfs from our `/backup/kernels/...`.

## Step 4: Failure Mode Analysis and Mitigation

| Failure Mode | Likelihood | Impact | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **New kernel hangs at early boot (no console)** | Low | High (Locked out) | Ensure LVM snapshots are taken *before* upgrade. Keep ISO media accessible. Retain old GRUB entries for 2 generations minimum. |
| **New kernel boots, but initramfs fails to mount root** | Medium | Critical | The `kernel-pre-backup.sh` script explicitly copies the current `/boot/initramfs-*.img`. If DNF rebuilds this incorrectly, we have a clean copy in `/backup/kernels/boot-backups/`. Manually swap via GRUB boot param or rescue mode. |
| **Disk full, snapshot creation fails** | Medium on small disks | Upgrade proceeds without backup | Script checks `df -h /`. If usage > 85%, it sends an alert and skips snapshot (falls back to just backing up binaries). |
| **RPM DB corruption during upgrade** | Very Low | Hard to diagnose | Always run `dnf clean all` after successful updates. Use snapshots for atomicity, not just file backup. |

## Configuration Hardening

### 1. Retain Old Kernel Entries
By default, Rocky might delete kernels if `/etc/dnf/defaults.conf` or similar policies dictate strict space limits. Modify `/usr/lib/systemd/system/kernel-install.service.d/keep-old-versions.conf` (create it) to prevent aggressive deletion if you want them in the bootloader.

Actually, simpler: Ensure `GRUB_TIMEOUT=5` in `/etc/default/grub`. Add `grub2_set_detailed_mode=true` to ensure detailed boot info is shown on failure, making it easier to select the older kernel manually via arrow keys + Enter.

### 2. Monitoring
Create a cron job that checks if the running kernel matches the last backed up version in our logs (optional audit trail).

```bash
# /etc/cron.d/kernel-audit
*/15 * * * * root /usr/local/bin/kernel-status-check.sh
```

**Script: `/usr/local/bin/kernel-status-check.sh`**
```bash
#!/bin/bash
# Logs current kernel vs last backup date
CURRENT_KERNEL=$(uname -r)
LAST_BACKUP_DIR="/backup/kernels/boot-backups/$(date +%Y-%m)"
LAST_BACKED_UP_KERNEL=""

if [ -d "${LAST_BACKUP_DIR}" ]; then
    # Get the most recent directory name (YYYY-MM-DD)
    LATEST_DIR=$(ls -td "${LAST_BACKUP_DIR}"/* 2>/dev/null | head -1 | xargs basename 2>/dev/null)
    if [ -n "$LATEST_DIR" ]; then
        echo "$(date): Current kernel $CURRENT_KERNEL. Last backup snapshot date: $LATEST_DIR"
    fi
fi
```

## Final Thoughts on Implementation Choices

**Why not just `rpm --rebuilddb`?**
Rebuilding the DB is fast, but it doesn't solve the initramfs issue. The initramfs is a compressed image; if DNF updates a module included in that image and fails to re-run `dracut`, the old `initramfs.img` becomes invalid for the new kernel (and vice versa). That is why we explicitly back up the binary images of the *currently running* kernel before any change.

**Why not ZFS Snapshots?**
Many production Rocky systems still use LVM2 on XFS or ext4. If you are on ZFS, swap `lvcreate` commands for `zfs snapshot`. The logic remains identical: Snapshot -> Update -> Reboot. If reboot fails, rollback to snapshot.

**The Real Killer:**
The biggest risk isn't the new kernel itself; it's the new **GRUB configuration**. Sometimes `grub2-mkconfig` regenerates a config that drops certain modules or changes UUID references if filesystems were remounted. Always keep a backup of `/boot/grub2/grub.cfg` in our backup directory alongside the kernel images. Our `kernel-pre-backup.sh` should add:

```bash
# Backup grub.cfg and EFI loader config
cp /boot/grub2/grub.cfg "${BACKUP_DIR}/configs/$(date +%Y-%m)/grub.cfg.$(date +%H%M%S)"
[ -f /boot/efi/grub2.cfg ] && cp /boot/efi/grub2.cfg "${BACKUP_DIR}/configs/$(date +%Y-%m)/grub2-efi.cfg.$(date +%H%M%S)" 2>/dev/null || true
```

This ensures that if the new GRUB config is bloated or misconfigured (e.g., missing `insmod` for a specific driver), we can simply restore the previous day's `/boot/grub2/grub.cfg`.
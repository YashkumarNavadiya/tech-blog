---
title: Breaking the Boot Loop with ZFS, Ransomware, and Broken Firmware
description: '# Breaking the Boot Loop with ZFS, Ransomware, and Broken Firmware...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: breaking-the-boot-loop-with-zfs-ransomware-and-broken-firmware
---

# Breaking the Boot Loop with ZFS, Ransomware, and Broken Firmware

**Author:** Infra Lead (Homelab)  
**Environment:** TrueNAS SCALE (Linux-based), Intel NUC with vPro, 128GB NVMe System, 4x 4TB HDD RAID-Z2 Pool.  
**Date:** October 2024  

---

### The Incident Timeline

Yesterday, I received an alert that a script had failed to execute on my primary storage controller. Upon SSH-ing in, `systemd-journald` showed ZFS I/O errors originating from the root dataset used for `/boot`. Worse, the bootloader partition (`/dev/disk/by-label/BOOT`) had been overwritten with a ransomware payload (specifically, a variant of LockBit masquerading as a system update).

Because my root dataset was ZFS and mounted read-only due to the corruption, I couldn't mount the filesystem. Because the bootloader was infected, `rEFInd` and `GRUB` both failed to hand off control to the kernel. The server sat at the BIOS screen for 18 hours while I tried to find a recovery path that didn't require physically swapping drives.

This post documents exactly how I recovered, the specific configuration choices that made it possible (or impossible), and the hard lessons learned about mixing high-durability storage protocols with boot requirements.

### Architecture Overview & Risk Assessment

My setup uses **ZFS on Root** for the entire system. This is a double-edged sword. On one side, you get checksums on every block; on the other, you lose direct LVM-style flexibility in partitioning.

**The Design Tradeoff:**
-   **Benefit:** Data integrity. If a bit flips or is encrypted by malware, ZFS detects it immediately at the I/O layer.
-   **Cost:** Bootloader complexity. The EFI System Partition (ESP) must be mounted and writable *before* you can mount the root pool to restore `/boot`. If the ESP itself is infected, standard `zfs boot` commands fail silently or hang.

**Critical Configuration Check:**
Ensure your `loader/uefi/efi/boot/rEFInd_x64.efi` is not symlinked to a path inside the ZFS root dataset if that dataset can be set read-only. In my case, I had:
```text
# Incorrect (Pre-recovery state)
/boot @ zroot:/boot  # Mounted read-only due to corruption detection
/loader/uefi/efi    # Mounted from ESP on nvme0n1p2
```
When the ransomware encrypted `nvme0n1p2` (the ESP), the boot chain died because `rEFInd` looked for its own manifest inside the infected ZFS pool or tried to load from a corrupted symlink.

### Recovery Procedure: Step-by-Step

I do not have a USB stick handy 90% of the time. I rely on PXE provisioning for large systems, but for a homelab NUC without external NICs, I need a local rescue method. Here is how I broke out of the boot loop using a pre-flashed USB stick containing `sysrescue-live-iso` and my custom ZFS recovery scripts.

#### Phase 1: Bypassing the Infected ESP

The ransomware hid itself by setting an immutable flag on the EFI System Partition after encrypting it, or simply overwriting the boot binaries.

1.  **Boot from Rescue Media:** Insert the USB and boot to `sysrescue`.
2.  **Identify Disks:** Run `lsblk` immediately. You will see `nvme0n1p2` (ESP) mounted as read-only or missing, and `zroot` (ZFS pool) visible but unmounted.
3.  **Force Mount ESP:** Even if the filesystem is dirty, we need to mount it to access the bootloader binaries or reset flags.
    ```bash
    mkdir /mnt/esp
    mount -o remount,rw /dev/disk/by-id/nvme-128GB-p2 /mnt/esp
    ```
    *Note: If `mount` fails with "Read-only file system", the ransomware has likely triggered a full disk encryption or the filesystem is too corrupted. Proceed to Phase 2.*

#### Phase 2: The ZFS Root Restore

Since I cannot mount `/`, I cannot run `zfs send/recv` or restore from my backup snapshot directly via standard tools. However, because ZFS supports remote replication and snapshotting, I had a `zfs send | zfs receive` pipeline ready to trigger once the root was accessible again. But first, we needed to fix the boot environment.

1.  **Reinstall rEFInd:**
    ```bash
    cd /mnt/esp/boot
    # Remove the infected symlink or binary
    rm -f loader/x64/rEFInd_x64.efi 
    # Copy clean copy from USB rescue media
    cp /media/rescue/uefi_boot_files/LoaderEFI/refind_x64.efi .
    ```
2.  **Verify ZFS Boot Partition:**
    My config mounts the `boot` dataset inside the pool for the kernel images.
    ```bash
    zfs list -H | grep boot
    # Ensure /zroot/boot is accessible. If it shows as "UNAVAIL", check checksums.
    zfs set readonly=off /zroot/boot
    mount /dev/disk/by-id/... (kernel path) /zroot/boot
    ```

#### Phase 3: Rebuilding the Kernel Image (The Hard Part)

Here is where most homelab setups fail. If you keep your kernel modules and initramfs on a separate LVM volume (common in Linux), mounting ZFS might not help if the *initramfs* generation script failed to pull in new keys or config.

Since I used `systemd-boot` instead of GRUB (because it's native to UEFI and simpler for ZFS root), the recovery was faster:

1.  **Re-generate Initrd:**
    ```bash
    # Assuming grub-install is available on rescue, or using systemd-boot directly
    update-initramfs -u -k all # If using Debian/Ubuntu based base images
    # Or for Arch-based:
    mkinitcpio -P
    ```
2.  **Copy Kernel to ZFS Boot:**
    If the kernel binary on disk was infected (rare, but possible if `/usr` is also in ZFS and encrypted), we must copy from a known good location.
    ```bash
    # Sync kernel from USB rescue media to /zroot/boot/loader/EFI/Linux/
    cp /media/rescue/kernel-image.efi /mnt/esp/boot/loader/EFI/Linux/
    update-boot-tools --install-kernel
    ```

#### Phase 4: Data Integrity Verification

Once the system boots successfully, **do not trust the ransomware didn't leave backdoors**. Before remounting read-write:

1.  **ZFS Scrub with Verification:**
    ```bash
    zpool scrub tank
    # Check for any data checksum failures immediately
    zdb /tank/home -t -o check_checksums=on
    ```
2.  **Compare File Manifests:**
    If I had `rsync` snapshots of my critical configs before the infection, verify them:
    ```bash
    rsync -av --checksum /backup/tank-home/ /zroot/home/
    # Note: Use --checksum to detect hidden bit-flips or encrypted content mismatches
    ```

### Failure Modes Observed

During this incident, I identified three specific failure modes in my design that are common in ZFS homelabs:

1.  **The Immutable Flag Trap:** Ransomware often sets `chattr +i` (Linux) or relies on UEFI attributes to prevent deletion. In ZFS, if you mount a dataset with `readonly=off`, but the underlying block is encrypted/corrupted, you get silent I/O errors until a scrub hits them.
    *   *Fix:* Use `zfs set can_modify_metadata=off` for datasets holding binaries. This prevents accidental (or malicious) attribute changes.

2.  **EFI System Partition Isolation:** Storing the ESP on an NVMe drive separate from the main ZFS pool is good for performance, but bad if that specific NVMe gets targeted.
    *   *Critique:* I should have placed a small "Rescue" dataset inside the ZFS pool (e.g., `zroot/rescue`) containing a minimal GRUB or systemd-boot config that can restore `initramfs` via `wget` to a known-good artifact if the local cache is corrupted.

3.  **Snapshot Deletion Policies:** My snapshot retention policy was set to daily for 7 days. If an attacker encrypts data and keeps files intact (to pass checksums) but modifies metadata, short-term snapshots might miss it.
    *   *Correction:* I am now implementing hourly snapshots for `/usr` and `/boot`, while keeping daily for `/home`. The cost of storage is worth the granularity to catch "living off the land" attacks that don't immediately destroy data.

### Final Recommendations for Homelab Builders

If you are running ZFS on Root (ZOL) in a homelab, accept this reality: **Recovery speed depends entirely on your ability to mount the boot partition.**

1.  **Always keep a USB Rescue ISO pre-flashed** with the exact kernel version and bootloader config you use. Do not assume `sysrescue` has the same kernel as yours.
2.  **Separate the ESP:** Keep the EFI System Partition on a dedicated NVMe stick or a small partition on the main system drive, but ensure it is formatted as FAT32 with no ZFS encryption layers that might complicate mounting.
3.  **Automated Bootloader Updates:** Use `update-boot-tools` (or equivalent for systemd-boot) to automatically re-scan and update GRUB entries every night via cron. This mitigates the risk of a broken symlink in `/boot/loader/entries/`.
4.  **Network-Based Rescue:** If physical USB access is impossible, ensure your PXE boot server has the same bootloader binaries available so a TFTP/NFS rescue image can spin up an emergency shell.

### Closing Thought

This recovery took about 2 hours once I realized the ESP was the primary victim. Without ZFS checksumming, I wouldn't have known the root dataset had integrity errors until a massive `ZFS I/O error` flooded the journal during boot. The paranoia of setting `readonly=on` on `/usr` and `/bin` initially caused me grief when installing packages via `apk`/`apt`, but it saved my day today.

In infrastructure engineering, the best security is redundancy, and the best redundancy is having a verified, reproducible recovery path that you have tested *without* triggering an alert first. I plan to run this exact scenario in a Docker container on a VM next week to validate the procedure without risking production data again.
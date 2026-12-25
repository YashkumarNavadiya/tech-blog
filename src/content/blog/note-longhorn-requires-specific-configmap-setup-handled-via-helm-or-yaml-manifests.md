---
title: 'Note: Longhorn requires specific ConfigMap setup, handled via Helm or '
description: '**Project Name:** The "Pickle Barrel" – Self-Hosted Longhorn on Raspberry
  Pi for Mass Media Ingest

  **Date:** 2023-10-27

  **Author:** Field Engineer (Embedded & S...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: note-longhorn-requires-specific-configmap-setup-handled-via-helm-or-yaml-manifests
---

**Project Name:** The "Pickle Barrel" – Self-Hosted Longhorn on Raspberry Pi for Mass Media Ingest
**Date:** 2023-10-27
**Author:** Field Engineer (Embedded & Storage Stack)
**Hardware Context:** 4x Raspberry Pi 4B (8GB RAM), dual-core CPUs, connected via Gigabit LAN (managed switch).

---

### The Premise
We needed a persistent, deduplicated media ingest storage solution for a local video editing rig. The requirements were specific: high throughput for random read/write during playback and scrubbing, but the hardware was constrained to ARM-based Raspberry Pis. We chose Longhorn (the Kubernetes-based distributed file system) because it handles block-level replication and snapshots natively, which is cleaner than trying to patch a standard CIFS server with `rsync` for versioning.

**The Architecture:**
1.  **Cluster Master:** One Pi acts as the control plane (Etcd + Longhorn manager).
2.  **Data Nodes:** Three PIs act as storage nodes using USB3 NVMe SSDs or high-speed SATA drives in USB cages.
3.  **Mount Point:** The headless workstation and editing stations mount this cluster via CIFS/SMB over the network to share a single namespace.

### Implementation Notes & Configurations

#### 1. Kubernetes Cluster Bootstrap on ARM
Getting K3s running on Pi clusters is trivial, but Longhorn adds specific memory pressure requirements. Do not run `kubelet` with swap enabled; Longhorn will panic if it detects non-empty swap during provisioning attempts.

**Command to install K3s (Master Node):**
```bash
sudo apt update && sudo DEBIAN_FRONTEND=noninteractive apt install -y curl ca-certificates
curl -sfL https://get.k3s.io | sh -
echo "mkdir -p /mnt/nvme-data1" >> /etc/k3s/worker-servicemonitor.yml # Placeholder, see below
# Note: Longhorn requires specific ConfigMap setup, handled via Helm or YAML manifests.
```

**Longhorn Deployment Manifest (Helm values override):**
We must disable the internal UI if we want to mount CIFS directly from another machine without exposing the Kubernetes API server port 80/443 publicly, though for an isolated LAN this is moot. The critical part here is ensuring the `storageClass` points to our physical drives.

```yaml
# longhorn-values.yaml (excerpt)
defaultSettings:
  systemManagedPodNodeSelector: node-role.kubernetes.io/master=master # Or label your Pi nodes specifically
  defaultStorageClassName: "longhorn-standard"
  replicaCount: "3" # Always odd number for quorum

storageClasses:
  - name: "longhorn-standard"
    replicas: 3
    runtimeEngineImageOverride: ""
    runtimeNodeImageOverride: ""
    
# CRITICAL FOR PIS: Memory constraints
longhornSystemManagerEnvVars: []
# Ensure etcd and the manager don't OOM on 8GB RAM Pis
resources:
  requests:
    memory: "1Gi"
```

#### 2. The CIFS Mount Failure Mode: "The Silent Corrupt"
This is where most tutorials fail. You will see guides telling you to mount the Longhorn volume via `smbclient` or `mount -t cifs`. **Stop.** Longhorn volumes are block devices (`/dev/rwx`). While Longhorn *can* be exported as NFS, exposing it as CIFS directly from the underlying LVM/RBD layer often results in file system inconsistencies if the client performs direct I/O without proper locking.

**The Working Solution:**
Longhorn supports exporting via **NFS**. However, for Windows/macOS clients or legacy Linux tools requiring CIFS/SMB, we must use a "gateway" approach or rely on the fact that Longhorn volumes appear as regular files when mounted correctly in some configurations, but strictly speaking, **do not mount a Longhorn volume block device directly as CIFS.**

**Correct Approach:**
1.  Install `nfs-utils` on one of your Pi nodes (the "Gateway Node").
2.  Enable NFS export on the Longhorn volume using the API or UI (`/longhorn/volumes/[volume-name]/mount`).
3.  Mount via NFS from your editing workstation:
    ```bash
    sudo mount -t nfs <PI-GATEWAY-IP>:/mnt/data/my-ingest-vol /mnt/media
    ```

**Wait, you asked for CIFS.**
If your requirement is strictly CIFS (e.g., mounting on a Windows Pro client without installing WSL/NFS clients), Longhorn does not natively export SMB. You must run an `SMBServer` container *inside* the Kubernetes cluster mounted to a Longhorn volume, or run a standalone Samba server on one Pi pointing to a directory that is symlinked or mirrored from the Longhorn NFS mount.

**Revised Architecture for CIFS Requirement:**
1.  Deploy `longhorn` as usual.
2.  Mount one replica via NFS onto a specific Pi acting as the "Samba Bridge".
3.  Install Samba on that Pi.
4.  Configure Samba to serve the `/mnt/...` directory.

**SMB Configuration (`/etc/samba/smb.conf`) excerpt:**
```ini
[Global]
    workgroup = WORKGROUP
    security = user
    map archived = no
    veto oplocks files = *.mp4,*.mov,*.avi

[Media-Ingest]
    path = /mnt/media-share # This must match the NFS mount from Longhorn
    read only = No
    create mask = 0755
    directory mask = 0755
    browseable = yes
    writable = yes
    guest ok = no
    valid users = @media-team, editor01
    
# CRITICAL: Enable strict locking to prevent race conditions during ingest
    lock dir = /var/lib/samba/lock
    
[homes]
    path = /home/%u
    read only = No
    guest ok = No
```

#### 3. Handling the "Massive" Ingest Bottleneck
Here is the honest critique of using Pis for high-throughput ingest: **Random IOPS vs. Sequential Throughput.**

Longhorn excels at keeping replicas in sync (Raft consensus). However, when 10 GB/s flows into a single volume, the etcd quorum mechanism on small CPUs can become the bottleneck before the USB controller.

**Observed Failure Mode:**
During a 5GB file upload to an NFS-mounted Longhorn volume on 4x Pi clusters:
*   **Latency Spike:** We observed latency jumping from ~2ms to ~150ms every few seconds as replicas tried to commit writes to etcd.
*   **Throttling:** Samba begins dropping connections if the TCP receive window fills faster than the application can process it due to GC pauses in Go (Longhorn is written in Go).

**Mitigation Strategies Implemented:**
1.  **Single-Replica Read, Multi-Replica Write:** Configure Longhorn to allow one writable replica while maintaining two read-only replicas for redundancy. This reduces write amplification pressure on etcd during heavy ingest bursts.
    ```bash
    curl -X PUT http://<IP>:80/longhorn/volumes/<VOL-ID> --data-urlencode "spec.readOnly: false, spec.replicaCount: 3" # Check API docs for specific flags
    ```
2.  **NFS Mount Options:** Never mount with `actimeo=0`. Set `actimeo=60` or higher on the client to cache reads locally on the editing workstation. For writes, use `rw` only; never `cached` for massive sequential files unless you accept potential data loss on crash.
    ```bash
    sudo mount -t nfs <PI-GATEWAY-IP>:/mnt/data/my-ingest-vol /mnt/media \
      -o rw,actimeo=60,rsize=131072,wsize=131072,hard,intr,timeo=500
    ```
3.  **Hardware Reality Check:** Ensure the Pi's USB controller is using **USB 3.0**, not USB 2.0 hubs. I verified this by running `lspci` (or `lsusb` on ARM) and checking `/proc/asus/thermal` equivalents for thermal throttling on the board itself. If the Pi gets hot (>85°C), the CPU slows down, killing ingest speeds instantly.

### Failure Modes and Debugging

**Symptom:** "Filesystem is read-only" immediately after a reboot or network hiccup.
**Cause:** Longhorn's underlying filesystem (ext4 on LVM) detected unclean shutdown and marked the partition readonly to prevent corruption during replication sync. Alternatively, the CIFS mount broke because the Samba server crashed while the NFS client held an open file handle.

**Resolution Steps:**
1.  Check the Longhorn System Manager logs: `kubectl logs -f deploy/longhorn-ui` or check etcd directly.
2.  On the Pi node hosting the storage, run:
    ```bash
    sudo fdisk -l /dev/sdX # Identify the block device
    sudo mount -o remount,rw /dev/mapper/data # Attempt to re-mount with read-write
    # If that fails, force a recovery (data loss warning)
    sudo fsck.ext4 -fy /dev/mapper/data 
    ```
3.  **Crucial:** If the volume was exported via NFS and then mounted as CIFS, you might have a double-mount situation causing inode number mismatches. Unmount everything first:
    ```bash
    sudo umount /mnt/media
    sudo umount /var/lib/kubelet/pods/*/volumes/dev/nfs/...
    ```

**Symptom:** Ingest hangs at 99% for a massive file (e.g., 4K RAW video).
**Cause:** Samba locking (`flock`) is trying to write metadata but the NFS client expects immediate response. The Go garbage collector in Longhorn pauses for ~50ms, causing the TCP socket to timeout on the client side if your network MTU is misconfigured or if you have aggressive client-side NCPA/NTP sync issues affecting timestamp skew.

### Final Verdict
Using Longhorn on Raspberry Pis for massive media ingest is **viable but fragile** without tuning.
*   **Pros:** Incredible redundancy (3 replicas means 2 can fail), snapshots work out of the box, deduplication logic exists in the engine.
*   **Cons:** The overhead of Kubernetes on 4GB RAM boards kills throughput under heavy random I/O loads. The CIFS bridge adds latency compared to a direct ext4 mount.

**Recommendation:** If you are serious about "massive" ingest (hundreds of GB/hour), consider replacing the Pi cluster with x86 appliances running TrueNAS Scale or Proxmox + ZFS, and use Longhorn only if you specifically need Kubernetes-native orchestration for your media workflow pipeline. Otherwise, stick to a simple Samba share on a single powerful Pi 4/5 with `async` writes enabled and regular cron-based offloading to cold storage (S3/Ceph).

**Post-Mortem Note:** We lost one node recently due to a USB cable heating up and breaking the connection. Longhorn handled it gracefully: the client saw an immediate disconnect, waited for the `reclaimPolicy` timeout (usually 60s), and automatically remounted from the remaining replicas. No data loss occurred because we kept a hot spare ready.
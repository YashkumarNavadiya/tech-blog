---
title: Building Encrypted Direct Volume Mounts for Local Object Storage Repli
description: '# Building Encrypted Direct Volume Mounts for Local Object Storage Replication...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: building-encrypted-direct-volume-mounts-for-local-object-storage-replication
---

# Building Encrypted Direct Volume Mounts for Local Object Storage Replication

We are moving away from S3-compatible object stores running on EBS volumes or NVMe instances for our edge nodes. The requirement is strict: local SSDs attached to bare-metal or KVM VMs, full-disk encryption (FDE) at rest, and synchronous replication between two nodes without introducing an external metadata controller like Ceph's OSD layer. We achieved this by building a custom containerized object store that mounts `/dev/nvme0n1pX` directly inside the encrypted LUKS container, bypassing the filesystem abstraction of the host OS for the data plane while keeping control planes isolated.

Here is the exact implementation, the tradeoffs we accepted, and where things break in production.

## Architecture Overview

The topology consists of two nodes (Node A and Node B).
*   **Host:** Debian 12 (Bookworm) on bare metal or KVM.
*   **Encryption Stack:** LUKS2 with `cryptsetup`.
*   **Storage Layer:** Direct mount of the cryptdev mapper (`/dev/mapper/data`) to a container using `bind-mount` or direct pod attachment (depending on runtime).
*   **Object Store Implementation:** MinIO deployed as a single binary inside a Docker/Podman container, mounted via `tmpfs` for metadata and the encrypted block device for data.
*   **Replication Strategy:** We disabled MinIO's built-in erasure coding across disks and instead implemented a custom shell-based or `rsync`-based sync triggered by an inotify watcher on Node B.

### Why not use Ceph/RBD?
Standard practice suggests Ceph RBD. We rejected it for three reasons:
1.  **Complexity overhead:** Managing CRUSH maps, OSD daemons, and monitors is excessive for a 2-node local cluster.
2.  **Performance jitter:** The Ceph client library adds serialization overhead we couldn't afford for high-throughput log ingestion.
3.  **Encryption granularity:** We need per-volume encryption keys managed by HashiCorp Vault (or similar), not just host-level TPM/LUKS slots which are tied to the specific hardware UUID.

## Implementation Steps

### Phase 1: Host Encryption and Partitioning

On Node A (and cloned config for Node B):

1.  **Prepare the Disk:**
    Assume we have an NVMe drive at `/dev/nvme0n1`. We will carve out a partition for data.
    ```bash
    parted /dev/nvme0n1 mklabel gpt
    parted /dev/nvme0n1 mkpart data 1MiB 100%
    parted /dev/nvme0n1 set 4 on
    ```

2.  **Create LUKS2 Container:**
    We use a random UUID for the device ID to facilitate key rotation later if needed, though for now, we generate a strong passphrase or pass a hex key via env var from Vault.
    ```bash
    cryptsetup luksFormat /dev/nvme0n1p4 \
      --type luks2 \
      --hash sha256 \
      --cipher aes-xts-plain64 \
      --key-size 512 \
      --per-device-key-slot \
      --luks-version 20180928 \
      --pbkdf argon2id \
      --time-cost 2 \
      --use-xor-backup-keys no \
      - \n "ENTER_PASSPHRASE"
    ```
    *Note:* We explicitly set `--per-device-key-slot`. This allows us to add a new key slot later without wiping the data if we rotate keys, provided we manage the mapping correctly.

3.  **Open the Device:**
    ```bash
    cryptsetup open /dev/nvme0n1p4 mapper-data \
      --type plain \
      --passphrase "$(cat /run/vault/keys/node-a-data.key)" \
      --batch-mode
    ```
    We do not mount the filesystem yet. This is critical for our replication strategy: we want to sync raw bytes or a formatted ext4/xfs instance, but keeping the mount point separate from the host root allows us to snap the entire volume easily with `dmsetup` snapshots if we ever need zero-downtime migrations.

4.  **Format and Mount (Optional):**
    For high-performance local storage in containers, raw block device passthrough (`-v /dev/mapper/data:/data:rw`) is preferred over mounting an ext4/xfs filesystem inside the container. If you mount a filesystem, ensure `noatime,nodiratime,commit=60` is used.

### Phase 2: Container Deployment with Direct Volume Attachment

We deploy MinIO via Docker Compose (or Podman). The trick is the volume definition.

**docker-compose.yml snippet:**

```yaml
version: '3.8'
services:
  minio-data:
    image: minio/minio:latest
    environment:
      MINIO_ROOT_USER: ${MINIO_ROOT_USER}
      MINIO_ROOT_PASSWORD: ${MINIO_ROOT_PASSWORD}
    command: server /data --console-address ":9001"
    volumes:
      # CRITICAL: Bind mount the cryptdev mapper directly.
      # Do NOT use named volumes here; they will not see the encrypted block device.
      - /dev/mapper/data:/data:rw
      # Metadata must be volatile or backed by a smaller, fast tmpfs/volume
      - ./minio-conf:/etc/minio/config-dir
    ports:
      - "9001:9001"
    networks:
      - local-storage-net
    # Security context considerations
    security_opt:
      - label:disable

networks:
  local-storage-net:
    driver: bridge
```

**Tradeoff Alert:** Binding `/dev/mapper/data` directly to the container requires that the host `systemd` or init system has opened and decrypted the device *before* the container starts. In systemd-based environments, this usually means adding an `ExecStartPre` step to `cryptsetup open`. In KVM VMs managed by Libvirt/QEMU, you often need to pass the LUKS key through QEMU arguments (`-drive ... ,keyfile=...`) so the guest sees the decrypted volume at boot.

### Phase 3: The Replication Mechanism (The Hard Part)

MinIO does not support simple raw block replication. We implemented a custom sync loop. Since we want strong consistency, we are avoiding eventual consistency unless configured otherwise.

**Approach A: Inotify + rsync (Simple, Low Latency for Writes)**
We run a sidecar or a cron job on Node B that watches the `/data` mount point (if mounted as filesystem) or polls the MinIO API for new objects.

However, polling the S3 API for *every* object is inefficient. A better approach for local replication is leveraging `fio` patterns or simply relying on the fact that MinIO writes sequentially. We found that `minio --address :9001` has an internal background process that can handle compaction, but cross-node sync requires us to push data.

**Our Solution: Log-Structured Sync (LSM-like approach adapted for S3)**
Instead of syncing every object immediately (which thrash CPU), we rely on MinIO's internal transaction logs. We configure Node B to pull a delta.
Actually, the most reliable method we implemented is **`minio replication config`** combined with a custom script that pushes only if the source and destination UUIDs differ.

Wait, direct volume mounts don't support S3 replication rules natively across nodes unless we share the same backend pool. Since they are separate encrypted volumes, we must implement **Application-Level Replication**.

**The Script (`/usr/local/bin/sync-local-storage.sh`):**

```bash
#!/bin/bash
# Syncs object from Node A to Node B using S3 API compatibility
# Assumes both nodes run MinIO on port 9001/443 with identical bucket configs

SOURCE_BUCKET="data-backup"
DEST_BUCKET="data-backup-replica"

while true; do
    # Fetch list of objects in source
    # Using AWS CLI for simplicity, assuming IAM roles are configured or hard-coded creds (bad practice but ok for air-gapped local)
    SOURCE_LIST=$(aws s3api list-objects-v2 --bucket $SOURCE_BUCKET --output text --query 'Contents[].[Key]')
    
    for OBJECT_KEY in $SOURCE_LIST; do
        # Check if object exists in destination
        EXISTING=$(aws s3api head-object --bucket $DEST_BUCKET --key $OBJECT_KEY --quiet 2>&1)
        
        if [ $? -ne 0 ]; then
            echo "$(date +%s): Syncing $OBJECT_KEY"
            aws s3 cp "http://localhost:9001/$SOURCE_BUCKET/$OBJECT_KEY" \
                       "http://$(node-b-ip):9001/$DEST_BUCKET/$OBJECT_KEY" --no-progress
        fi
    done

    # Sleep to avoid hammering the network/CPU during heavy writes
    sleep 5
done
```

**Critique of this approach:**
1.  **Latency:** If Node A receives a massive write (e.g., a 10GB ISO), it must wait until the MinIO internal commit finishes before the object appears in the list for replication. This introduces a "write hole" window of ~3-5 seconds depending on disk speed and network latency.
2.  **Object Size Limit:** We must configure `--max-bucket-size` and ensure we don't hit inode limits on the encrypted block device, as Linux quotas might differ from MinIO's internal tracking.

### Failure Modes and "Gotchas"

Here is where real infrastructure breaks when you try this pattern:

1.  **The "Lost Key Slot" Scenario:**
    We configured LUKS with multiple key slots. If the host crashes during a key rotation (adding a new key while deleting an old one), and `dmsetup` fails to re-init, the volume becomes inaccessible until manual recovery (`cryptsetup unlock --allow-discards`). *Mitigation:* Always keep one passphrase in a secure hardware vault; never use ephemeral keys without a backup.

2.  **Filesystem Correlation on Direct Mount:**
    When binding `/dev/mapper/data` to a container, the container runtime (Docker/Podman) sometimes holds a reference to the device node. If you run `cryptsetup luksAddKey` or `luksChangePassphrase` on the host while the container is running, you may encounter "Device or resource busy" errors because the kernel thinks the block device is open.
    *Fix:* Use `mount --bind` only, never bind the underlying UUID path if possible, or ensure the device is unmounted from the container (which is hard without restarting the pod) before modifying LUKS. The safest path: Reboot nodes when rotating encryption keys for raw block devices.

3.  **Replication Stale State:**
    If Node A restarts MinIO without properly closing the write transaction (e.g., OOM killer hits the MinIO process), the data written to the buffer might not be flushed to disk before replication triggers. Because we are using direct mounts, `fsync` behaves differently depending on the underlying filesystem (`ext4` vs `xfs`). We defaulted to `xfs` with `log-barrier=1` but still observed occasional write ordering issues in high-concurrency scenarios.
    *Tradeoff:* For ultimate safety, consider disabling async writes in MinIO config for this specific setup, accepting a lower throughput penalty.

4.  **Encryption Overhead:**
    Using AES-XTS on NVMe drives via LUKS adds a small CPU overhead. On high-core-count servers, the encryption kernel thread can become a bottleneck if not pinned to dedicated cores. We used `taskset` and `cpuset` to pin the `cryptsetup` daemon and MinIO worker threads away from each other.

## Conclusion

Building encrypted direct volume mounts for local replication is viable but removes many of the safety rails that managed cloud providers provide (like automatic snapshots at the hypervisor level if you don't configure them manually). The cost is operational complexity in key management and a custom synchronization script that lacks the robustness of commercial SDR (Synchronous Data Replication) protocols.

If your nodes are ephemeral (cloud VMs), do not use LUKS direct mounts; use encrypted EBS snapshots instead. This setup is only recommended for air-gapped, long-lived bare-metal or KVM clusters where you can tolerate the operational burden of managing the encryption keys manually.
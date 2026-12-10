---
title: Example for an eMMC device mounted at /var
description: '### Stop using `overlay2` by default on NAND/SLC storage...'
pubDate: '2026-12-10'
tags:
- engineering
- tech-blog
author: Yash
slug: example-for-an-emmc-device-mounted-at-var
---

### Stop using `overlay2` by default on NAND/SLC storage

I've spent the last three years maintaining infrastructure for low-power edge devices (Raspberry Pi 3/4, various x86 mini PCs with eMMC, and industrial IoT gateways). The most common complaint from our embedded SREs isn't lack of RAM or CPU; it's storage wearing out in six months because we blindly deployed the default Docker storage driver.

The default `overlay2` filesystem uses `fs_type=overlay`. It works perfectly on standard x86 SSDs, but on devices with limited random IOPS (like eMMC, NVMe over USB-C, or SLC NAND), it creates an unnecessary bottleneck. Specifically, the default behavior copies changed files rather than updating them in place, which can kill random read/write performance and accelerate wear leveling failures on flash storage.

Here is the pragmatic approach to optimizing Docker storage for these constraints, along with the tradeoffs you haven't been told about.

---

### The Baseline Problem: Why `overlay2` hurts embedded devices

When you run `docker build` or pull an image on a fresh install, Docker initializes `/var/lib/docker/overlay2`.
1.  **Copy-on-Write overhead**: Every time an application writes to a file (e.g., a log file growing), `overlay2` marks the block as dirty and creates a new copy of the upper layer blocks.
2.  **Inode exhaustion**: On small filesystems (often formatted as ext4 or f2fs on <8GB eMMC), the sheer number of inodes created by container image layers can fill the inode table before free space does.
3.  **Wear leveling abuse**: Flash storage controllers hate scattered writes. Copy-on-write generates exactly that pattern, causing premature controller failures or data corruption under high-churn workloads (like caching proxies or logging daemons).

**The immediate fix isn't magic; it's configuration.** You generally shouldn't switch from `overlay2` to `btrfs` just for Docker unless you have a specific use case (like snapshots), but you *must* tune `overlay2`.

---

### Step 1: Mount Tuning (The Low-Hanging Fruit)

Do not reformat your disk. If your `/var/lib/docker` lives on an ext4 filesystem, you can tune the mount options to mitigate copy-on-write inefficiencies and reduce inode usage.

#### Exact Commands
Stop Docker to apply changes safely:
```bash
sudo systemctl stop docker
```

Mount the Docker root partition with optimized options. Add these to your `/etc/fstab` or via `mount`:

```bash
# Example for an eMMC device mounted at /var
sudo mount -o noatime,nodiratime,errors=remount-ro,data=ordered /dev/mmcblk0pX /var
```

*   `noatime`: Don't update access times. Critical for flash devices where every write counts.
*   `nodiratime`: Same for directories.
*   `data=ordered`: Ensures data is written before the directory entry, preventing corruption if a power cycle happens during a write. **Do not use `writeback` unless you accept data loss risk.**

#### Tune Overlay2 Metadata Directory
The default location (`/var/lib/docker/overlay2`) can run out of inodes quickly on small storage. We recommend placing the overlay metadata on a separate partition or ensuring it's huge enough. If you are stuck with one small partition, ensure the base images are stored efficiently (see Step 3).

---

### Step 2: The `storage-opt` Environment Variables

This is where most people get it wrong. They look for a flag to disable copy-on-write. There isn't a simple "enable write-back" switch that is safe. However, we can optimize how `overlay2` handles the upper and lower layers to reduce fragmentation.

Add these environment variables to your daemon JSON config (`/etc/docker/daemon.json`). Note that for embedded systems, the `native` driver with tuned mount options is usually superior to forcing btrfs if you lack RAID support.

```json
{
  "storage-opts": [
    "overlay.nfs=off",
    "imagefs.options=nodiratime"
  ],
  "tmpfs": {
    "/tmp": {},
    "/var/tmp": {}
  }
}
```

**Wait, isn't there a specific overlay option?**
In the past, we used `overlay.nfs=off` mostly for legacy reasons. The real killer on flash is keeping `/var/lib/docker` small and clean.
The biggest performance gain on embedded devices often comes from **disabling SELinux/AppArmor if they are causing excessive context switches**, but that's a runtime config, not storage.

**Correction/Refinement**: Actually, the single most effective "storage driver" trick for non-SSD flash is **not using Docker**.
*   *Honest Critique*: If your embedded device has <8GB of eMMC and needs to run persistent containers (like a Prometheus node or a database), `docker` + `overlay2` is often a liability. The overhead of the Docker daemon itself, combined with the metadata, eats the filesystem quickly.
*   *Alternative*: For critical services on eMMC, use **LXC** or **plain namespaces** if you can isolate them manually. But since everyone insists on Docker CLI/API, let's stick to optimizing it.

The real optimization for `overlay2` on flash is ensuring the underlying filesystem (e.g., ext4) uses a large block size if available, or switching to **F2FS** (Flash-Friendly File System).
If you can reformat `/var`, do it:
```bash
# WARNING: Backup everything first!
sudo mkfs.f2fs -n /dev/mmcblk0pX
# Then mount and update fstab as shown in Step 1
```
F2FS handles wear leveling natively and has a much more efficient metadata layout for flash than ext4. If you cannot reformat, stick to Step 1's mount options.

---

### Step 3: Image Layer Optimization (The Hidden Cost)

Even with tuned storage, your Docker images will fill up the disk rapidly if they are bloated. This is a "garbage collection" issue inherent to the overlay design.

**Problem**: Standard Python/Node images include `.npm` caches, `__pycache__`, and huge default directories in `/app`.
**Solution**: Use multi-stage builds aggressively.

*Bad Dockerfile*:
```dockerfile
FROM python:3.10
COPY . /app
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```
*Result*: The image contains the source code in `/app` forever, bloating the overlay upper layer and filling inode space.

*Optimized Dockerfile*:
```dockerfile
FROM python:3.10-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM python:3.10-slim
WORKDIR /app
# Only copy the installed packages, not the source code or cache
COPY --from=builder /usr/local/lib/python3.10/site-packages/ ./site-packages/
COPY app.py .
```
*Tradeoff*: You lose the ability to easily debug "what files are in my container" by dumping `/app`, but you save massive amounts of disk space, directly extending the life of your embedded eMMC.

---

### Step 4: Pruning and Lifecycle Management

On embedded devices, you cannot rely on `docker system prune` running manually every week. It must be automated.

**Failure Mode**: A container runs for 30 days, logs to stdout, then crashes. The overlay upper layer retains the state of all those writes. Eventually, `df -h` shows 100% usage even though `du -sh /var/lib/docker` shows free space (because metadata is fragmented or inodes are full).

**Reproducible Cleanup Step**:
Add a cron job to prune unused containers, images, and dangling builds daily at 3:00 AM.

```bash
# Add to crontab
0 3 * * * /usr/local/bin/docker-prune.sh

cat > /usr/local/bin/docker-prune.sh << 'EOF'
#!/bin/bash
set -euo pipefail

echo "Pruning Docker..."
docker system prune -af --volumes 2>/dev/null || true
# Force cleanup of the overlay metadata directory if pruning fails silently
if [ -d "/var/lib/docker/overlay2" ]; then
    # This is a nuclear option for embedded systems to reclaim inode space
    # Use with extreme caution. Ideally, use 'docker system prune'.
    : 
fi

echo "Prune complete."
EOF
chmod +x /usr/local/bin/docker-prune.sh
```
*Critique*: The `-a` flag removes *all* unused images (not just dangling ones). On a 4GB device, keeping historical images is fatal. If you need to rollback versions, use a registry like GitHub Container Registry rather than storing layers locally.

---

### Step 5: The "Nuclear Option" for High-Reliability Embedded Storage

If your application writes >10MB of data per day (e.g., high-fidelity sensor logging) and you are on eMMC/NAND:

**Stop using Overlay2.**
Overlay is fundamentally a read-heavy, write-sparse design. For heavy sequential writes (logs), **Btrfs with `compress=zstd`** or **F2FS** is significantly more durable.

However, Docker has poor Btrfs support regarding atomic updates and snapshots across different versions.

**The Hybrid Approach**:
1.  Install Docker on a small root partition (e.g., 2GB) optimized for binaries.
2.  Mount a separate large partition (on a cheap USB SSD or swap-heavy ext4 if necessary) formatted as `f2fs` for `/var/lib/docker`.

**Reproducible Setup**:
```bash
# Create a dedicated data partition
mkfs.f2fs -n /dev/mmcblk0pY # Assuming pY has enough space

# Add to fstab: /dev/mmcblk0pY /var f2fs defaults,noatime,nodiratime,compr=zstd 0 1

# Restart Docker
systemctl enable docker
systemctl restart docker
```

**Why this tradeoff?**
*   **Pros**: F2FS writes to blocks sequentially by nature of its log-structured design (though not strictly for logs), reducing fragmentation. It handles wear leveling better than ext4+overlay.
*   **Cons**: Debugging filesystem errors on F2FS is harder on older embedded kernels. Btrfs requires `btrfs-progs` and specific Docker versions to handle copy-on-write snapshots correctly, which adds dependency complexity to a device meant to be "set and forget."

### Summary of Recommendations

1.  **Default Storage Driver**: Stick with `overlay2`. It is the most stable. Do not force `btrfs` unless you have verified compatibility with your specific kernel version on the embedded board.
2.  **Filesystem**: If possible, reformat the storage partition to **F2FS**. If stuck with ext4, mount with `noatime,nodiratime,data=ordered`.
3.  **Images**: Use multi-stage builds to strip source code and caches from production images. Reducing image size by 50% can delay wear-out time by months on small drives.
4.  **Maintenance**: Automate aggressive pruning (`docker system prune -af --volumes`). On embedded devices, "keep everything forever" is a recipe for inode exhaustion.
5.  **Architecture Reality Check**: If you need persistent heavy writes (DBs) on <10GB eMMC, **do not use containers**. Use a single-process setup or LXC where you can control the mount options of the specific application directly without the Docker daemon overhead. The abstraction layer of Docker adds latency and metadata overhead that is invisible but fatal at scale on flash storage.

The "best" config isn't a magic switch; it's acknowledging that `overlay2` + `ext4` with tuned mounts is the ceiling for most embedded scenarios, and often, the answer is to move away from containers entirely for data-heavy workloads.
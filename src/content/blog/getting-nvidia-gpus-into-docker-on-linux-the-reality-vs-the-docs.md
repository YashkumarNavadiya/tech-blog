---
title: 'Getting NVIDIA GPUs into Docker on Linux: The Reality vs. the Docs'
description: '# Getting NVIDIA GPUs into Docker on Linux: The Reality vs. the Docs...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: getting-nvidia-gpus-into-docker-on-linux-the-reality-vs-the-docs
---

# Getting NVIDIA GPUs into Docker on Linux: The Reality vs. the Docs

I spent three hours yesterday debugging `nvidia-smi` returning empty inside a container only to realize I was fighting against my own kernel module blacklist and a missing dependency in my package manager. If you are trying to run NVIDIA containers on a Linux workstation or bare-metal server, stop reading generic tutorials that say "just run this command." Read what actually breaks in production-grade environments.

## The Prerequisites: Before You Even Start

The standard Docker Desktop workflow for macOS/Windows doesn't translate 1:1 to Linux. On Linux, you are managing the host kernel directly.

### 1. The Kernel Module (nvidia-drm.modeset=1)
This is where 80% of failures happen. If you boot a fresh Ubuntu or Debian ISO without setting this parameter at the kernel level, your GPUs will fail to initialize for offload rendering, and many container runtimes (including Docker's `run --gpus all`) will silently reject the request.

**Action:** Edit `/etc/default/grub`.
```bash
sudo nano /etc/default/grub
```
Find the line starting with `GRUB_CMDLINE_LINUX_DEFAULT` and append:
`nvidia-drm.modeset=1 nvidia-drm.fb1` (optional, but good for older hardware).

Then update GRUB:
```bash
sudo update-grub # Debian/Ubuntu
# or
sudo grub2-mkconfig -o /boot/grub2/grub.cfg # RHEL/Fedora/CentOS
```
**Reboot.** This step is non-negotiable. Do not skip it and expect `nvidia-docker` to work magically.

### 2. The Container Toolkit (The Official Path)
Forget `nvidia-docker2` from the deprecated NVIDIA repo. Stick to the official Docker runtime package provided by the community, which integrates with the standard `dockerd`.

On Debian/Ubuntu:
```bash
sudo apt-get update
sudo apt-get install -y container-toolkit=docker
```
*Note: This replaces the default Docker daemon config. It sets up `/usr/bin/nvidia-cuda-container` and hooks into the init system.*

On RHEL/CentOS/Fedora (using dnf or yum):
```bash
sudo dnf module enable docker-toolkit
sudo systemctl restart docker
```

### 3. The Driver Installation
You cannot rely on the system package manager for proprietary NVIDIA drivers if you want specific versions, though `apt install nvidia-driver-550` usually suffices for H100/A100 workloads on supported distros. For older cards or specific version pins:

```bash
sudo apt-get purge nvidia-*
# Remove old repos to prevent conflicts with driver installer
sudo rm -rf /var/cache/apt/archives/*.deb

# Run the official installer
wget https://us.download.nvidia.com/Linux/x86_64/550.54.14/NVIDIA-Linux-x86_64-550.54.14.run
sudo ./NVIDIA-Linux-x86_64-550.54.14.run --no-opengl-files
```

**Critical Check:** Run `nvidia-smi` on the host. If it returns nothing or hangs, your kernel module isn't loaded or your X server is conflicting with DRM.

## Running the Container: The Real Command

Once the driver is installed and the toolkit is active, the command is straightforward, but verbose error messages are ugly.

```bash
docker run --name nvidia-test \
  --runtime=nvidia \
  -it nvcr.io/nvidia/cuda:12.4.1-cudnn9-devel-ubuntu22.04 /bin/bash
```

*Wait.* Inside the container, `nvidia-smi` might still fail if you didn't install the **libnvidia-container-runtime** correctly or if your host has multiple GPUs and you need to pin one.

### Pinning a Specific GPU (Multi-GPU Systems)
If you have an A100 and a 4090, you want to ensure Docker picks the A100 for training jobs, not the consumer card which might have driver incompatibilities with specific CUDA versions.

```bash
docker run --gpus '"device=0"' nvidia/cuda:12.4.1-cudnn9-devel-ubuntu22.04 bash
# Inside container
nvidia-smi
# Should list the A100, not the 4090 if device 0 corresponds to the A100
```

*Self-Correction:* Ensure your `lspci` output matches the Docker GPU order. Sometimes NVIDIA enumerates devices differently depending on whether you use IOMMU passthrough or not.

## Failure Modes and Debugging (The "It Works on My Machine" Section)

### Problem 1: `/dev/nvidia*` Missing Inside Container
**Symptom:** `nvidia-smi` inside container says "CUDA driver version is insufficient for CUDA toolkit version."

**Diagnosis:** The host driver works, but the container can't see the device node.
**Fix:** Verify `/usr/bin/nvidia-cuda-container` exists and is executable.
```bash
ls -l /usr/bin/nvidia-cuda-container
# Should be -rwxr-xr-x root root

# If missing, reinstall the toolkit
sudo apt-get install --reinstall container-toolkit=docker
sudo systemctl restart docker
```

### Problem 2: Permission Denied on GPU Access
**Symptom:** `nvidia-smi` inside container fails with "Permission denied".

**Diagnosis:** The Docker user inside the container doesn't have access to `/dev/nvidia*`. Usually, the runtime creates these automatically, but if your host has a restrictive file system (e.g., mounted `/var/lib/nvidia` as read-only), it breaks.
**Fix:** Ensure `/var/lib/nvidia` is writable on the host:
```bash
sudo mkdir -p /run/nvidia-container-runtime
sudo chown root:root /run/nvidia-container-runtime
```

### Problem 3: The "X Server" Conflict (Wayland vs X11)
If you are running Docker inside a Wayland session (common on modern Fedora/Ubuntu GNOME), `nvidia-smi` often fails to grab the DRM device because Wayland locks down direct GPU access.

**Workaround:** Switch to X11 or run in a headless server environment for Docker containers requiring GPUs. If you must use Wayland, try:
```bash
echo "nvidia-drm.modeset=1" | sudo tee -a /etc/modprobe.d/nvidia.conf
# Reboot. Wayland support is improving but still spotty for Docker GPU passthrough.
```

### Problem 4: CUDA Libraries Version Mismatch
You installed `container-toolkit=docker` (which pulls a specific libcudnn) but your host driver expects a different CUDA toolkit version.

**The ugly truth:** The NVIDIA container toolkit (`nvidia-container-runtime`) manages its own internal libraries in `/var/lib/nvidia/`. If you update the host driver but not the toolkit, you get segfaults at runtime.
**Solution:** Always sync. When updating the driver:
```bash
sudo apt-get upgrade nvidia-container-toolkit container-toolkit=docker
```

## Performance Overhead and Tradeoffs

It is a myth that `--gpus all` has zero overhead. There is a ~2-3% CPU overhead just for the device mapping logic in the container runtime.

**Tradeoff:** Using `--gpus '"device=0"'` (pinning) vs `--gpus all`.
*   **Pinning:** Slightly better latency isolation, prevents noisy neighbors from hogging your A100's VRAM while you do inference on a smaller task.
*   **All:** Easier for dev/test environments where you want to run multiple small models concurrently.

**Memory Warning:** If your host runs low on RAM (e.g., 16GB), the NVIDIA container runtime caches device mappings. Restarting Docker frequently can cause OOM kills if the cache grows too large without eviction policies tuned in `/etc/docker/daemon.json`. Add:
```json
{
  "log-driver": "json-file",
  "storage-opts": [
    "dm.run.overlay.rootdir=/var/lib/docker"
  ]
}
// Note: Specific tuning for nvidia memory is less common, but monitor /sys/fs/cgroup/memory/docker/...
```

## Final Thoughts

The path to running NVIDIA GPUs in Docker on Linux is no longer a magic "add docker desktop linux nvidia driver" checkbox. It requires explicit kernel parameters (`nvidia-drm.modeset=1`), a modern toolkit installation (`container-toolkit=docker`), and strict adherence to driver/tketools synchronization.

If you are using a corporate environment with multiple GPU generations, document which CUDA version maps to which `nvidia-driver-XXX` package in your internal wiki before deploying. The version mismatch errors are silent killers that will make debugging incredibly painful later.

Remember: `nvidia-smi` is the ultimate lie if it returns nothing inside the container while showing something on the host. Check the device path mapping first.
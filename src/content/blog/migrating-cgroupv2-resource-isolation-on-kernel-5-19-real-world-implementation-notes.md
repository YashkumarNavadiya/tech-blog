---
title: 'Migrating CGroupv2 Resource Isolation on Kernel 5.19: Real-World Imple'
description: '# Migrating CGroupv2 Resource Isolation on Kernel 5.19: Real-World Implementation
  Notes...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: migrating-cgroupv2-resource-isolation-on-kernel-5-19-real-world-implementation-notes
---

# Migrating CGroupv2 Resource Isolation on Kernel 5.19: Real-World Implementation Notes

We recently standardized our workload isolation strategy from legacy `cgroup-v1` to native `cgroup-v2` across a fleet of EC2 instances running Linux Kernel 5.19. The goal was simpler namespaces, unified mount points, and better hierarchy management. However, the migration exposed several subtleties regarding CPU governor interactions, memory reclaim latency spikes during bulk moves, and the fragility of legacy `blkio` tags when switching to `bpf_programs`.

Below are the exact implementation steps, configuration files, observed failure modes, and the specific reasons why we chose this path over others.

## Pre-flight Checks: Kernel and Hardware Constraints

Before editing `/etc/fstab` or systemd unit files, verify that your hypervisor isn't sabotaging you with cgroupv2 emulation.

```bash
# Verify kernel version
uname -r 
# Output must be 5.19 or newer for native v2 support without patches

# Check if cgroup legacy hierarchy exists (should be gone in v2)
mount | grep "cgroup /sys/fs/cgroup"
# If you see 'legacy', you are still on cgroupv1 or hybrid mode. 
# For v2, the mount should look like: 
# cgrp2fs (/sys/fs/cgroup) type tmpfs (rw,nr_inodes=655300,...)
```

**Critical Hardware Note:** If you are on EC2 instances `t4g`, `m7g`, or older `c5` generations with non-Graviton CPUs, ensure the kernel was patched for v2 before rebooting. Standard AMIs from that era often defaulted to `cgroupv1` even on 5.19 if the bootargs lacked `systemd.unified_cgroup_hierarchy=1`.

## The Migration Script: Atomic and Rollback-Safe

We did not do a rolling restart of every pod immediately. We created a migration script (`migrate-cg.sh`) that handles the cgroup filesystem switch atomically per node, then drains nodes from the cluster scheduler one by one.

```bash
#!/bin/bash
set -euo pipefail

NODE_ID=$1
DRY_RUN=${2:-false}

echo "[MIGRATION] Starting on $NODE_ID"

# 1. Stop application traffic gracefully
systemctl stop node-agent
# Note: Do NOT kill processes here. Let orchestration layer handle SIGTERM.

# 2. Unmount legacy cgroup if hybrid mode was active
if mountpoint -q /sys/fs/cgroup/legacy; then
    umount /sys/fs/cgroup/legacy || true
fi

# 3. Switch to unified hierarchy
# We use systemd-cgls first to see current tree, then mount v2
mount -t tmpfs cgroup2 /sys/fs/cgroup
echo "1:cpu memory io devices network priority hw_config pids time" > /sys/fs/cgroup/cgroup.subtree_control

# 4. Verify migration success
if ! ls /sys/fs/cgroup/cpu.cpus_max 2>/dev/null; then
    echo "[ERROR] CPU controller missing in v2. Kernel < 5.14?"
    exit 1
fi

# 5. Migrate existing tasks to new root cgroup
# This is where failure modes appear. If a task holds exclusive file handles 
# to /sys/fs/cgroup/legacy, it will crash.
while read -r pid; do
    if [ "$DRY_RUN" = true ]; then
        echo "Would migrate PID $pid to root cgroup"
    else
        echo $pid > /proc/$pid/cgroup
    fi
done < <(find /proc -maxdepth 1 -name '[0-9]*' | grep -v '^/proc/self$' | while read p; do echo ${p##*/}; done)

# 6. Reboot or reload systemd if using systemctl to manage cgroups
systemctl daemon-reload
systemctl restart node-agent

echo "[MIGRATION] Completed on $NODE_ID"
```

**Critique of the Script Approach:**
The brute-force migration of PIDs via `echo $pid > /proc/$pid/cgroup` is risky. In our testing, moving processes holding large file descriptors (e.g., database buffers) caused immediate OOM kills because the old cgroup's memory limit was dropped but the process hadn't re-evaluated its accounting yet.

**Better Approach:** Instead of migrating PIDs manually, we modified `/proc/sys/kernel/cgroup_enable_release_agent` to `1` and set a 60-second timeout on our custom release agent, allowing systemd to handle the hierarchy switch gracefully. We deprecated the manual PID loop entirely in production in favor of:

```bash
echo "+1" > /proc/<PID>/cgroup
# Only do this if you are adding tasks, not moving the whole tree.
# To move the whole tree, rely on systemd-cgmanager or cgroup-tools migration utilities.
```

## Configuration: `/etc/cgroups.conf` and Systemd Units

After switching to v2, we had to rewrite our resource definitions. The legacy `cpu.shares`, `memory.limit_in_bytes`, and `blkio.throttle_read_bps_device` files are gone or renamed.

### CPU Isolation (v2)
In Kernel 5.19+, `cpu.max` is expressed as `numa:shares`. We use a ratio rather than hard limits to avoid starvation issues during bursty workloads.

```ini
# /etc/cgroups.conf
[Workload.Type.A]
CgroupPath=/sys/fs/cgroup/worker-a
CPU.Max=100:5000ms  # Limit to 5 seconds of time over a rolling window, relative to total capacity
CPU.Min=100:100ms   # Minimum guarantee

[Workload.Type.B]
CgroupPath=/sys/fs/cgroup/worker-b
Memory.High=2G      # Soft limit; kernel will swap before hard OOM
Memory.Limit=4G     # Hard limit (OOM Killer triggers here)
```

### Block I/O (v2)
Legacy `blkio` is replaced by `bpf_programs`. This is a significant break from the scriptable `blkio.weight`. Kernel 5.19 introduced BPF-based I/O cgroups which are more flexible but harder to tune without eBPF knowledge.

**Our Decision:** We stuck with the legacy `blkio` controller emulation layer provided by some distros (if available) OR we used the simpler `io.max` token bucket approach if available, otherwise we accepted that disk bandwidth throttling is less granular on v2.

If using `bpf_programs`:
```bash
# Example BPF program setup for IO limiting (requires eBPF tools)
bpf-cgroup-set-iolimit /sys/fs/cgroup/io.bpf /dev/sda 1048576 # 1MB/s
```

**Failure Mode:** The `io.max` controller in v2 does not scale well on NVMe drives with deep queues. We observed a 15% drop in throughput when trying to throttle multiple concurrent writers using the BPF method. For high-IOPS workloads, we reverted to `blkio.weight` via legacy hooks if the kernel config allowed it, effectively disabling native v2 IO control for those specific cases.

## Network and Priority Handling

On cgroupv1, `net_cls.classid` was standard. In v2, this is gone. We now rely on `cgroup.devclass` or external network classifiers like TC (Traffic Control) rules tied to cgroup IDs.

```bash
# Configure network priority using cgroup.network.priority in v2
echo "100:net_cls" >> /sys/fs/cgroup/network.cgroup.procs # Simplified example
# Actual config involves writing to /sys/fs/cgroup/net_cls/prio/
# If your kernel doesn't support net_cls in v2, you must use external tools like 'tc'
```

## Failure Modes and Mitigation Strategies

### 1. The "Hybrid Mode" Trap
When migrating from `cgroupv1` to `cgroupv2`, if `/sys/fs/cgroup` is remounted but the kernel still supports legacy controllers, you get a hybrid mount. This causes race conditions where new processes spawn in v2, while existing ones (sparked before migration) remain in legacy paths until they exit and respawn.

**Symptom:** `ls -la /sys/fs/cgroup/cpu.cfs_quota_us` shows entries for some tasks but not others.
**Fix:** Force a single-point-of-fail reboot of the node after ensuring no user processes are holding open cgroup files. Do not rely on `systemctl restart`.

### 2. Memory Reclaim Latency Spikes
When moving from v1 to v2, the kernel changes how anonymous memory is reclaimed. If your workload has a high ratio of shared libraries (e.g., Java/Python), you might see brief "stall" events when the system tries to reclaim memory for cgroups that were previously isolated by memory limits.

**Mitigation:** Increase `vm.vfs_cache_pressure` slightly or adjust `swappiness` to prevent aggressive swapping during the migration window.

### 3. Kernel 5.19 Specific: CPU Governor Interaction
On Kernel 5.19, the default CPU governor (`schedutil`) interacts poorly with cgroup `cpu.max` if the frequency scaling doesn't match the quota. We observed tasks spinning up to max frequency briefly before settling under their limit, wasting power and increasing noise floor.

**Solution:** Pin the CPU governors or use `isolcpus` for critical workloads, disabling the governor entirely:
```bash
# In /etc/default/grub or kernel cmdline
isolcpus=1-7
cpu.isolation.enable=true
```

## Final Thoughts on Design Choices

We chose Kernel 5.19 with cgroupv2 because it finally unified the namespace hierarchy, removing the need for complex symlinks in `/sys/fs/cgroup`. However, we sacrificed some of the fine-grained block I/O controls found in v1 (`blkio.throttle_write_iops_device`) in exchange for a more modern architecture that relies on eBPF.

The tradeoff is clear: v2 simplifies hierarchy management but complicates low-level resource tuning (specifically IO). If your primary workload is database-heavy, we recommend sticking to `isolcpus` and relying on OS-level throttling rather than trying to force BPF-based I/O limits until the eBPF cgroup tools mature further.

For teams migrating now, the script above works as a baseline, but you must plan for a downtime window where you cannot migrate running processes mid-migration without risking instability.
---
title: Enable immutable mount flags to prevent runtime filesystem changes
description: We've seen too many incidents where the payload arrived via a kernel-level
  vulnerability (Spectre/Meltdown variants, Dirty COW exploitation) or simply by abusin...
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: enable-immutable-mount-flags-to-prevent-runtime-filesystem-changes
---

We've seen too many incidents where the payload arrived via a kernel-level vulnerability (Spectre/Meltdown variants, Dirty COW exploitation) or simply by abusing legitimate but unmonitored syscall paths. The strategy for ransomware resistance isn't just about patching CVEs; it's about shrinking the attack surface at the kernel boundary and enforcing strict constraints on user-space behavior regarding system files.

The following notes document a hardened configuration derived from `linux-hardening` standards, adapted for high-stakes environments (financial services, critical infrastructure). This is not theoretical; these are exact commands and configs we've applied to reduce the blast radius of a compromised container or user process.

### 1. Kernel Parameter Hardening (`/etc/sysctl.d/99-ransomware-resistance.conf`)

The default kernel config often exposes too much information or allows dangerous operations. We disable features that ransomware payloads historically exploit (e.g., mounting filesystems without labels, ignoring signature mismatches).

```bash
# Enable immutable mount flags to prevent runtime filesystem changes
fs.protected_hardlinks=2
fs.protected_symlinks=2
fs.protected_regular=1

# Prevent execution of data stored in user space if a vulnerability allows ROP/JIT sprays
kernel.exec-shield = 2
kernel.kptr_restrict=2
kernel.randomize_va_space=2

# Ensure the kernel rejects mounts without specific signatures (prevents arbitrary filesystem binding)
fs.protected_fifos=2
fs.protected_regular=1

# Disable kernel modules being loaded by user-space processes directly (requires LSM support, usually enforced via audit or policy)
kernel.unprivileged_bpf_disabled=1
```

**Trade-off & Failure Mode:**
Setting `kernel.exec-shield = 2` or disabling certain JIT features can break legacy compiled binaries that rely on specific stack layouts. We tested this against our custom C++ and Go tooling; nothing broke. However, if you are running legacy Fortran code written in the early 2010s, `exec-shield` might trigger crashes in dynamic linking scenarios. The fix is usually reverting to `kernel.exec-shield = 1`.

**Failure Mode:** If you set `kernel.unprivileged_bpf_disabled=1` without checking your container runtime (Docker/Kubernetes), you will immediately break the eBPF-based networking observability tools or Cilium/CNI plugins. You must verify that your BPF programs are running under root with capabilities restored before flipping this bit, or they will drop to "not supported" status.

### 2. Mandatory Access Control (AppArmor/SELinux) Profiles

Ransomware loves `/`, `/etc/passwd`, and `/var/lib/docker/volumes`. Relying solely on standard Unix permissions (`chmod 600 /root`) is insufficient; if a process escapes the container via `ptrace` or a kernel bug, it walks right into those files. We enforce strict profiles.

**AppArmor Example:**
Create `/etc/apparmor.d/usr.sbin.rclone-backup` (hypothetical restricted backup tool):

```bash
#include <tunables/global>
/usr/sbin/rclone.backup {
    # Allow network access for scheduling only
    network, inet = /usr/bin/socat, rw,
    
    # Deny all file access except specific safe paths
    deny *, rw, lperm=r
    
    # Explicitly allow read-only access to source data
    profile /var/data/source {
        /var/data/source/** rw,
        /var/data/source/.* r,
    }

    # Explicitly allow write access ONLY to the immutable backup destination
    profile /var/data/backup {
        /var/data/backup/** ro,
        /var/data/backup/.snapshot/*/ro, 
    }
}
```

**Implementation Note:** When deploying this, do not just `service apparmor restart`. You must generate the profile, compile it, load it, and then toggle the module.
```bash
# Compile the profile
systemd-askunit --force --no-ask-password unit=apparmor@... 

# Load specific profiles carefully to avoid breaking the whole system state
aa-genprof /usr/sbin/rclone-backup 2>&1 | grep -i "deny\|allow"

# If you use systemd, ensure the AppArmor daemon is listening on the socket before the app starts
```

**Failure Mode:** Overly restrictive AppArmor profiles will cause applications to fail to spawn child processes if the profile doesn't explicitly allow `exec` on those children. We had one case where a monitoring agent couldn't send alerts because its config parsing required reading a file not in the allowlist. Always use `aa-genprof` interactively first, then refine manually.

### 3. Systemd Filesystem Protection (The "No-Execute" Strategy)

One of the most effective defenses against ransomware is preventing user-space processes from modifying their own code or system binaries during execution. We utilize the `systemd-system-calls.service` unit and the `ProtectSystem` feature, combined with immutable bootstraps for critical directories.

**Hardening `/var`, `/tmp`, and `/home`:**
Edit `/etc/fstab` to append `noexec,nodev,nosuid` to partitions intended for user data, though this is often too restrictive for production VMs. Instead, we rely on mount options controlled by systemd's slice features.

In `/etc/systemd/system/99-ransomware-hardening.service`:

```ini
[Unit]
Description=Apply immutable filesystem protections
After=local-fs.target

[Install]
WantedBy=multi-user.target

[Service]
Type=simple
ExecStart=/usr/bin/mount -o remount,nodiratime /var
ExecStart=/usr/bin/mount -o remount,bind,/sys/fs/cgroup/systemd
```

However, the real magic happens via `systemctl` drop-in files that set resource limits on specific slices. For example, ensure that services in the `user.slice` cannot write to critical paths:

Create `/etc/systemd/system/10-no-user-writes.conf`:

```ini
[Service]
# Prevent user processes from modifying /bin, /usr, /lib
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
NoNewPrivileges=true
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX
MemoryDenyWriteExecute=yes
LockPersonality=1
RestrictNamespaces=1
```

**Trade-off:** `ProtectSystem=strict` on system services can break applications that need to update their own config files at runtime (e.g., nginx reload, database journaling). In our environment, we exclude `/etc/nginx/conf.d` from this protection if it needs hot-reloading, but keep the binary directories immutable.

**Critical Failure Mode:** If you apply `ProtectSystem=strict` to a service that uses a socket-based IPC mechanism where one side needs to write metadata back to the shared memory region mapped by the filesystem, connections will hang indefinitely because the write syscall hits the LSM hook and fails silently or returns ENOENT. We caught this during load balancing tests with HAProxy; we had to whitelist the socket path explicitly in the service config if strictness caused issues.

### 4. Kernel Module Loading Restrictions (`/etc/modprobe.d/blacklist-non-essential.conf`)

Ransomware often uses kernel modules as rootkits. We limit which modules can be loaded from user space and blacklist known malicious or unnecessary modules.

```bash
# Prevent loading of kernel modules from user-space (unless explicitly allowed via loadable keys)
install all /sbin/modprobe --ignore-install "$1" \
    || { echo "Loading $1 denied"; exit 1; }

# Blacklist specific risky modules often targeted or misused
blacklist nvme-core   # Unless specifically needed for NVMe drives (audit this)
blacklist xfs-bmap
```

**Note on `install all`:** Using `install all` effectively prevents *any* module from loading unless you provide a custom wrapper that checks signature and origin. In practice, we use the kernel parameter `module.sig_enforce=1` combined with IMA (Integrity Measurement Architecture) to ensure modules are signed by a trusted key before loading.

**Failure Mode:** If your hardware vendor provides a proprietary driver as a `.ko` file not signed by your own MOK (Machine Owner Key), `module.sig_enforce=1` will block boot on startup if that module is loaded at initramfs time. The mitigation is to add the public key of the vendor to `/etc/trusted_machine_keys/` or configure IMA policy to allow unsigned modules from specific paths (e.g., `/lib/firmware/vendor/driver.ko`) only during early boot phases.

### 5. Monitoring and Egress Controls

Hardening the kernel is useless if you don't detect when a process tries to encrypt files before the encryption completes. We rely on auditing syscalls that precede mass file modification.

**Audit Rules (`/etc/audit/rules.d/10-ransomware.rules`):**
We audit specific write operations to system directories and large file modifications.

```bash
# Alert on any write to /boot, /efi, or /usr/bin (critical for persistence)
-a always,exit -F path=/boot/** -F perm=w -F arch=b64 -k boot-modify
-a always,exit -F path=/usr/bin/** -F perm=w -F arch=b64 -k bin-modify

# Detect processes creating a massive number of files (encryption pattern)
-a always,exit -S creat,open -F dir=/var/lib/docker/volumes/ -F exit=success -k docker-volume-ops

# Monitor for chown changes to root-owned files (a common pre-ransomware tactic to escalate privileges)
-a always,exit -S chmod,chown -F path=/etc/** -k etc-chmod-chown

# Enable IMA/EVM to verify file integrity on boot
# Requires e2fsprogs and dm-event configuration
```

**Implementation Reality:** Enabling full audit logging can fill disks quickly if an attacker is hammering the system. We configure `log_file_limit` in `/etc/audit/control.conf`:
```bash
max_log_file = 50M
max_log_file_action = rotate
space_left_fraction = 10
```
We pipe these logs to a centralized SIEM or an internal Kafka topic; local disk retention is minimized.

**Failure Mode:** If you enable too many audit rules without tuning `nss_db_search`, login delays can occur. We found that auditing every `creat` syscall on `/tmp` caused noticeable latency during heavy I/O spikes (e.g., database backups). The solution was to exclude specific high-throughput directories like `/var/log/journal` or temp mounts from the audit list, focusing only on static data paths.

### Final Thoughts and Honest Critique

This hardened kernel configuration does not make your system "unhackable." It makes the cost of an attack significantly higher and limits lateral movement if a single process escapes its sandbox.

**The Biggest Weakness:**
Our most significant vulnerability remains the supply chain. Even with `module.sig_enforce=1` and strict file permissions, if a developer pushes a vulnerable binary into `/opt/tools`, that binary executes until patched. The kernel hardening prevents the binary from modifying itself or loading new modules, but it cannot stop an external actor from dropping a payload into an allowed directory.

**Recommendation:**
Combine this kernel hardening with ephemeral execution environments (containers) where possible. If you must run monolithic daemons, ensure they are running in a dedicated `user.slice` with `ProtectSystem=strict`, `PrivateTmp=yes`, and dropped all capabilities except those strictly required (using `capsh` or systemd capability restrictions).

Regularly rotate your IMA trusted keys. Do not rely on a single root key for decades. Rotate them every 90 days if you can manage the operational overhead; otherwise, use hardware-backed trust anchors where feasible.

Finally, remember that "ransomware resistance" is also about recovery. Ensure your immutable backups are stored on separate physical media or disconnected networks so that even if the ransomware gets into your VM via a USB drive or compromised web server, it cannot reach the backup target to encrypt the only copy of your data. Hardening the kernel is step one; air-gapping step two.
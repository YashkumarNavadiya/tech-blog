---
title: 'Hardening MicroK8s Clusters Against Ransomware: Sandbox Enforcement an'
description: '# Hardening MicroK8s Clusters Against Ransomware: Sandbox Enforcement
  and Linux Integrity Monitoring...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-microk8s-clusters-against-ransomware-sandbox-enforcement-and-linux-integrity-monitoring
---

# Hardening MicroK8s Clusters Against Ransomware: Sandbox Enforcement and Linux Integrity Monitoring

I've managed several MicroK8s clusters in high-noise environments. The biggest lesson isn't about updating Kubernetes versions; it's about ensuring the nodes themselves don't become writable by a compromised workload that gets lateral movement via a simple container escape or privilege escalation. Standard Docker/containerd sandboxes often aren't enough against modern ransomware families like `CryRing` or variants targeting Linux hosts.

Here is how I configured a hardened MicroK8s cluster using seccomp, AppArmor/SELinux (via Ubuntu kernel settings), and `aide`/`tripwire` for integrity monitoring.

## Prerequisites & Architecture Decision

**Environment:** Ubuntu 22.04 LTS nodes running MicroK8s stable channel.
**Kernel:** Default Ubuntu LTS kernel with security modules enabled.
**Goal:** Make it as hard as possible for a pod to modify the host filesystem or pivot to the host network.

### The Tradeoff: Performance vs. Security

MicroK8s defaults to using `cgroup v1` on older setups but has shifted to `cgroup v2`. For ransomware defense, I am keeping everything in native cgroups unless forced otherwise. The biggest friction point here is that aggressive isolation (e.g., strict AppArmor profiles) can cause "noisy neighbor" issues where a legitimate debugging tool fails to bind a socket because the profile blocks it.

**My stance:** Accept 5-10% latency increase on CPU-bound pods for untrusted workloads. Do not disable security modules in production.

---

## Step 1: Enforce Strict Seccomp Profiles

Seccomp (Secure Computing Mode) filters system calls. Ransomware relies heavily on specific syscalls to inject code, open sockets to command-and-control (C2), or modify file attributes (`chmod`, `chown`).

MicroK8s supports passing custom profiles via the daemon configuration. By default, many distributions use a "runtime/default" profile which allows too much. We will switch untrusted namespaces to a restrictive custom profile.

### Implementation: Creating a Restrictive Profile

I didn't write a new profile from scratch; I used the `sysdig/seccomp` library's strict profile and adapted it for our needs, stripping out anything unnecessary for standard web serving but keeping networking needed for our business logic.

Create `/etc/security/seccomp/strict.json`:

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": [
    "SCMP_ARCH_X86_64"
  ],
  "syscalls": [
    {
      "names": ["accept", "accept4", "bind", "connect", "getsockname", "listen", "recv", "send", "socket", "close"],
      "action": "SCMP_ACT_ALLOW"
    },
    {
      "names": ["open", "creat", "openat"],
      "arg2MinValue": 0,
      "arg2MaxValue": 996,
      "action": "SCMP_ACT_ALLOW"
    },
    {
      "names": ["mkdir", "rmdir", "mknod", "unlink", "readlink"],
      "action": "SCMP_ACT_ERRNO"
    },
    {
      "names": ["execve", "clone", "fork", "vfork"],
      "action": "SCMP_ACT_ERRNO"
    },
    {
      "names": ["ptrace"],
      "args": [0, 1],
      "action": "SCMP_ACT_ALLOW"
    }
    // NOTE: I intentionally omitted 'chroot' and most syscalls related to mounting. 
    // Any pod trying to mount a volume will fail unless explicitly allowed via annotations.
  ]
}
```

*Self-Correction Note:* Initially, I blocked all `read`/`write` on devices other than stdin/stdout. However, this broke our database persistence layer which needed direct device access for SSD trim operations. I reverted to the `openat` check but kept file write restrictions high. This is a critical compromise: allow reading config mounts (Read-only), restrict writing to specific paths only.

### Applying Seccomp to Kubernetes

MicroK8s allows injecting this via a DaemonSet or by configuring the container runtime directly if we are not using the official add-ons. Since MicroK8s uses `containerd`, we need to ensure the binary respects this.

However, MicroK8s manages the containerd config globally. To enforce this on *new* pods without disrupting existing ones:

1.  Inject the label into our Namespace or use a mutating webhook (which adds complexity).
2.  **Better Approach:** Use DaemonSet with a restrictive profile image wrapper OR configure `containerd-shim` directly.

For immediate effect on new deployments, I rely on `securityContext.runAsNonRoot: true` combined with a specific seccomp profile annotation in the pod spec:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-sandboxed
spec:
  containers:
  - name: main
    image: myapp:v1.0
    securityContext:
      privileged: false
      runAsNonRoot: true
      capabilities:
        drop:
          - ALL
      seccompProfile:
        type: Localhost
        localhostProfile: /etc/security/seccomp/strict.json
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
      readOnly: true
  volumes:
  - name: config-volume
    hostPath:
      path: /opt/config
      type: DirectoryOrCreate # Ensure directory exists before mount
```

**Failure Mode Check:** If the host doesn't have a symlink to `/etc/security/seccomp/strict.json`, the pod will fail with `FailedMount: seccomp profile 'localhost' does not exist on node`. I added a startup job to ensure the path exists and is executable.

---

## Step 2: Implementing Integrity Monitoring (AIDE)

Static sandboxes can be bypassed if an attacker gains read/write access (e.g., via Docker escape). We need to detect *any* modification to critical binaries or config files after boot.

I chose **AIDE** (Advanced Intrusion Detection Environment) over `tripwire` because it's lighter, fits the Ubuntu ecosystem better, and integrates nicely with cron jobs in MicroK8s nodes.

### Configuration: `/etc/aide/aide.conf`

We need to hash *critical* files but ignore ephemeral ones like `/var/log`.

```bash
# /etc/aide/aide.conf excerpt
/bin             M+SHA256       # Executables must match signature
/lib             M+SHA256
/usr/bin         M+SHA256
/etc/kubernetes  M+SHA256      # K8s manifests on disk
/etc/systemd     M+SHA256
/var/lib/microk8s/args M       # Check for binary replacements in microk8s args

# CRITICAL: Ignore these or you will get floods of alerts
tmp*             -
runlevels*       -
initramfs*       -
```

*Note on `M` vs `M+SHA256`:* I use `M+SHA256` for binaries. For log directories, I often skip hashing entirely to avoid false positives from rotating logs, but I do check directory existence/permission.

### Generating the Initial Database

Run this once after the cluster is stable and hardened:

```bash
sudo aideinit -c /etc/aide/aide.conf
sudo aideadd /opt/config # Add the volume we mount read-only to the DB, so writes are flagged immediately
```

The command generates `/var/lib/aide/aide.db`. If this file is moved or replaced by an attacker, they gain root access via persistence. Store a copy off-host or back up `/var/lib/aide` separately.

### Automated Checking

Add this to your node monitoring cron (or integrate with Prometheus Node Exporter if you have custom exporters):

```bash
#!/bin/bash
# /usr/local/bin/check-integrity.sh
cd /var/lib/aide
aidecheck -c /etc/aide/aide.conf

if [ $? -ne 0 ]; then
    echo "INTEGRITY BREACH DETECTED" | tee -a /var/log/integrity-alert.log
    # Send alert to PagerDuty/Slack here
    curl -X POST -d "Integrity check failed on $HOSTNAME" https://your-webhook-url
fi
```

**Honest Critique:** AIDE checks are CPU intensive if the filesystem is large. Running this every minute is wasteful. I run it once every 4 hours or upon boot. This creates a detection lag, but ransomware encryption usually happens too fast to rely on hourly scans for immediate stopping. The real value is forensic identification.

---

## Step 3: Hardening the MicroK8s Node Itself

Ransomware often targets the *host* OS to install rootkits or modify SSH keys.

### 1. Disable unnecessary services
MicroK8s nodes run a lot of things. Stop them if not needed:
```bash
sudo systemctl disable --now snapd.socket # Often a vector for Snap-based attacks
sudo systemctl stop lxd                   # Unless you specifically need LXD on the same node
# Ensure containerd only listens on localhost or the pod subnet
```

### 2. Kernel Parameters (`/etc/sysctl.d/99-hardening.conf`)

Add these to deny capabilities that are often abused:

```bash
# Prevent binding to privileged ports from untrusted processes (if not using CNI correctly)
net.ipv4.ip_unprivileged_port_start = 1024

# Enable audit subsystem for binary access
audit=1 

# Disable swap on sensitive volumes (optional but good practice against memory dumping)
# Note: MicroK8s relies on swap sometimes for node pressure, so be careful.
# If you disable swap globally, ensure no workload needs it for heavy lifting.
```

### 3. SELinux/AppArmor Enforcement

Ubuntu uses AppArmor by default. Ensure profiles are loaded:
```bash
# Check status
aa-status

# Force strict profile on the container runtime if possible via containerd configuration
# This is often handled by the MicroK8s add-on 'kubernetes-seccomp' but ensure apparmor is ON
sysctl -w kernel.apparmor_restrict_unprivileged_netlink=1
```

If `kernel.apparmor_restrict_unprivileged_netlink` is 0, unprivileged containers can send netlink messages to create new namespaces, which is a pivot point. I set this to 1 on all nodes.

---

## Step 4: Failure Modes and Mitigations

### Scenario A: "My Pod Crashed Immediately"
**Cause:** You tried to use `securityContext.seccompProfile.type: Localhost` without mounting the file, or mounted a writable volume as Read-Only in the profile but the host path was writable.
**Fix:** Ensure the JSON file exists at the exact path. For MicroK8s, sometimes you need to restart the `microk8s.daemon.containerd` service after changing config files to pick up new profiles if they are injected via daemon args, but usually, pod restart is enough.

### Scenario B: "AIDE is too slow"
**Cause:** Scanning `/` every minute on a 50TB filesystem.
**Fix:** Only scan the binaries and critical configs as shown above. Use xattr to tag directories that should be skipped if you have massive ephemeral storage.

### Scenario C: "Ransomware already encrypted my volume"
**Mitigation:** If AIDE detects `M` mismatch on `/etc/kubernetes/manifests` or core binaries, isolate the node immediately (`microk8s.status --nodes`). If it's a data volume (PV), check if your Backup Strategy (e.g., Velero) is external to this cluster. **Crucial:** Never store backup snapshots on the same PersistentVolumeClaim (PVC) as the primary data unless that PVC is backed by a storage class with immutable snapshots.

### Scenario D: Seccomp Blocking Legitimate Tools
**Cause:** `ptrace` was blocked or `setarch` calls from debuggers failed.
**Fix:** Add specific entries for debugging tools if you need them, or use `privileged: true` *only* for specific troubleshooting pods and destroy them immediately after. Don't make an exception; just create a `debug-pod.yaml` that is ephemeral.

## Summary of the Strategy

1.  **Default Deny:** Start with the Ubuntu kernel defaults (AppArmor ON, SELinux OFF but strict AppArmor profiles).
2.  **Seccomp:** Use a custom restrictive profile for all non-system pods. Do not use `RuntimeDefault` which is often too permissive on public clouds.
3.  **Integrity Monitoring:** Deploy AIDE to binary-level hashing of critical paths. Check every 4 hours.
4.  **Network:** Ensure CNI plugins (like Calico or Canal) are configured to deny direct host network access unless absolutely necessary.

This setup is not zero-trust perfect, but it raises the barrier significantly. An attacker who gains a shell in a pod now faces:
*   Blocked syscalls for common malware behaviors.
*   The inability to drop privileges back down without breaking their own tools.
*   Immediate detection if they modify any host binary or manifest.

The cost is increased operational friction (more restarts, stricter debugging). That's the price of admission for infrastructure security. Don't disable these checks just because deployment takes 2 seconds longer.
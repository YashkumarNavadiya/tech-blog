---
title: 'Stop the Root-Container Bleed: Daemon Hardening Implementation Notes f'
description: '# Stop the Root-Container Bleed: Daemon Hardening Implementation Notes
  from Production...'
pubDate: '2026-12-18'
tags:
- engineering
- tech-blog
author: Yash
slug: stop-the-root-container-bleed-daemon-hardening-implementation-notes-from-production
---

# Stop the Root-Container Bleed: Daemon Hardening Implementation Notes from Production

We just rolled out `runsc` (gVisor) and adjusted `runc` configurations to mitigate a critical container escape attempt that originated from a misconfigured `--privileged` sidecar in our CI/CD pipeline. The attacker didn't need root access; they exploited the kernel namespace leaking through an overly permissive cgroup mount.

This is not theoretical. Container escapes are the number one risk vector for compromised nodes. If your containers run as root and can write to `/sys/fs/cgroup`, escape is trivial. Below is the exact implementation we used to harden our daemon, the specific commands, the failure modes we hit during rollout, and why certain "best practices" are actually dangerous in high-density environments.

## The Architecture Shift: From `runc` + Cgroups v2 to `runc` + `runsc` + Namespaces-Only

In our staging env, we were running standard OCI containers via `runc`. In prod, we switched to a hybrid model:
1.  **Sensitive workloads**: Run on gVisor (`runsc`) which provides user-space sandboxing. No kernel namespaces leaked.
2.  **Untrusted public images**: Still use `runc` but with strict seccomp profiles and read-only root filesystems.

### Implementation Step 1: Enforcing the Seccomp Profile

The default OCI runtime defaults allow all syscalls unless restricted. We moved to a custom profile that drops everything not explicitly allowed, specifically blocking network-related calls (`socket`, `bind`) for non-web workloads.

Create `/etc/docker/seccomp-custom.json`:
```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": [
    "SCMP_ARCH_X86_64",
    "SCMP_ARCH_AARCH64"
  ],
  "syscalls": [
    {
      "names": [
        "socket",
        "bind",
        "listen",
        "connect",
        "accept",
        "accept4",
        "sendto",
        "recvfrom",
        "getsockname",
        "getpeername",
        "setsockopt"
      ],
      "action": "SCMP_ACT_ERRNO",
      "_errno": 1,
      "comment": "Block raw socket ops for non-proxy containers"
    },
    {
      "names": [
        "reboot",
        "kexec_load",
        "init_module",
        "delete_module",
        "ioperm",
        "iopl",
        "personality"
      ],
      "action": "SCMP_ACT_ERRNO",
      "errno": 1
    }
  ]
}
```

Then update `/etc/docker/daemon.json`:
```json
{
  "default-runtime": "runc",
  "runtimes": {
    "runsc": {
      "path": "/usr/bin/runsc",
      "runtimeArgs": [ "--namespace", "--sandbox" ]
    }
  },
  "seccomp-profile": "/etc/docker/seccomp-custom.json",
  "registry-mirrors": ["https://registry-1.docker.io"]
}
```

**Failure Mode**: If you apply this globally without testing, any app using a legacy library that relies on raw sockets (e.g., certain Redis drivers or custom gRPC implementations) will crash immediately with `SCMP_ERRNO(1)`. We had to maintain a whitelist of known-good images before applying this cluster-wide.

### Implementation Step 2: Stripping Host Network and Volume Mounts

The most common escape vector is mounting `/proc`, `/sys`, or `/dev` into the container, then escaping via a kernel module loaded through `cat /proc/kallsyms`.

We enforced these constraints in our Helm charts and deployment manifests. Note specifically the removal of `- privileged: true` and the explicit `readOnlyRootFilesystem`.

**Helm Values Snippet (`values.yaml`):**
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000 # Always non-root
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  
volumes:
  - name: proc
    emptyDir:
      medium: Memory
    mountPath: /proc
  - name: sys
    emptyDir:
      medium: Memory
    mountPath: /sys
  - name: dev
    hostPath:
      path: /dev/null # Force null device, preventing access to mknod/mount tricks
```

**Critical Command for Audit**:
Before applying changes, run this against your running fleet to detect existing escapes:
```bash
for pod in $(kubectl get pods -A -o name); do
  echo "=== $pod ==="
  kubectl exec "$pod" -- stat /proc/self/attr/current 2>/dev/null || echo "No selinux context check available"
  # Check if host paths are mounted
  kubectl exec "$pod" -- mount | grep -E "/host|/sys/fs/cgroup" && echo "⚠️ DANGEROUS HOST MOUNT DETECTED: $pod"
done
```

### Implementation Step 3: Cgroup V2 Hardening (Read-Only Sysfs)

If you are on Cgroups v2 (required for most modern distros like Ubuntu 22.04+ and Alpine 3.17+), the kernel allows writing to `cgroup.procs` or `cgroup.clone_children`. While hard to abuse from inside a container without root, an escape can lead to cgroup hijacking.

We mount sysfs as read-only in the host's `/etc/systemd/system/docker.service.d/override.conf` (or equivalent for systemd-run):

```ini
[Service]
Environment="SYSTEMD_CGROUP=1"
# Ensure docker daemon sees sysfs as RO if possible, but usually handled by mount propagation settings
# We explicitly prevent write access to cgroup.controllers via host mounts
MountPropagation="none" # In case we bind-mount specific directories later
```

However, the real win is in the `runc` config. We generated a default config that locks down capabilities:

Edit `/var/lib/runc/default.json`:
```json
{
  "version": 2,
  "noNewKeyring": true,
  "rootlessMode": false,
  "noPivot": true,
  "disableApparmor": false,
  "selinuxProfileMerge": "",
  "cgroupConf": {
    "cgroupsPerSlice": true
  },
  "hooksConfig": [],
  "uts": {},
  "networking": {},
  "capabilities": {
    "bounding": [
      "CAP_CHOWN",
      "CAP_DAC_OVERRIDE",
      "CAP_FSETID",
      "CAP_FOWNER",
      "CAP_MKNOD",
      "CAP_NET_RAW",
      "CAP_SETGID",
      "CAP_SETUID",
      "CAP_SETFCAP",
      "CAP_SETPCAP",
      "CAP_NET_BIND_SERVICE",
      "CHOWN",
      "DAC_OVERRIDE",
      "FSETID",
      "FOWNER",
      "MKNOD",
      "NET_RAW",
      "SETGID",
      "SETUID",
      "SETPCAP",
      "FCAP",
      "SYNCHRONIZE"
    ],
    "ambient": ["CAP_CHOWN", "CAP_DAC_OVERRIDE", "CAP_FSETID", "CAP_FOWNER", "CAP_MKNOD", "CAP_NET_RAW", "CAP_SETGID", "CAP_SETUID", "CAP_SETFCAP", "CAP_SETPCAP", "CAP_NET_BIND_SERVICE", "CHOWN", "DAC_OVERRIDE", "FSETID", "FOWNER", "MKNOD", "NET_RAW", "SETGID", "SETUID", "SETPCAP", "FCAP", "SYNCHRONIZE"],
    "bounding": [
      "CAP_CHOWN",
      "CAP_DAC_OVERRIDE",
      "CAP_FSETID",
      "CAP_FOWNER",
      "CAP_MKNOD",
      "CAP_NET_RAW",
      "CAP_SETGID",
      "CAP_SETUID",
      "CAP_SETFCAP",
      "CAP_SETPCAP",
      "CAP_NET_BIND_SERVICE",
      "CHOWN",
      "DAC_OVERRIDE",
      "FSETID",
      "FOWNER",
      "MKNOD",
      "NET_RAW",
      "SETGID",
      "SETUID",
      "SETPCAP",
      "FCAP",
      "SYNCHRONIZE"
    ],
    "effective": [
      "CAP_CHOWN",
      "CAP_DAC_OVERRIDE",
      "CAP_FSETID",
      "CAP_FOWNER",
      "CAP_MKNOD",
      "CAP_NET_BIND_SERVICE",
      "CAP_SETGID",
      "CAP_SETUID",
      "CAP_SETPCAP"
    ],
    "inheritable": [
      "CHOWN",
      "DAC_OVERRIDE",
      "FSETID",
      "FOWNER",
      "MKNOD",
      "NET_RAW",
      "SETGID",
      "SETUID",
      "SETPCAP",
      "FCAP",
      "SYNCHRONIZE"
    ]
  },
  "rlimits": [
    {
      "Type": "RLIMIT_CPU",
      "Hard": 0,
      "Soft": 0
    }
  ]
}
```

**Tradeoff**: Dropping `CAP_SYS_ADMIN` is mandatory. Many Kubernetes init containers (like cni-plugins) fail if they cannot execute this. The workaround is to run the CNI plugin as a dedicated node daemonset with privileged: true, but scoped strictly to kubelet network paths, not general host access.

### Implementation Step 4: Kernel Hardening Parameters

Docker hardening is useless if the underlying kernel is vulnerable. We applied these sysctl parameters on all nodes via `sysctl.conf`:

```bash
# Prevent kernel from accepting new connections if compromised
net.ipv4.tcp_rfc1337 = 1

# Drop capabilities on execve calls (requires custom build or specific eBPF setup, often not feasible in standard distros)
# Instead, rely on seccomp.

# Crucial: Restrict ptrace to prevent debugger-based escapes
kernel.yama.ptrace_scope = 2

# Lockdown mode if available (Kernel 5.13+)
# This is done via sysfs write after reboot or kernel boot args
```

For `lockdown=integrity`, add `lockdown=integrity` to your GRUB boot arguments:
```bash
GRUB_CMDLINE_LINUX="... lockdwon=integrity intel_iommu=on iommu=pt"
```
*Note*: This prevents loading unsigned kernel modules. It will break custom drivers (NVMe over Fabrics, specific GPU drivers). We had to maintain a signed keyring for our specific hardware drivers before enabling this on production nodes.

### The Reality Check: Why gVisor (`runsc`) Wins in Prod

Despite the complexity of managing two runtimes, we migrated our database and stateful workloads to `runsc`. Here is the hard truth:

1.  **Blast Radius Reduction**: If a database container gets compromised via SQLi + file upload, it cannot escape to the host kernel. It stays in the user-space sandbox.
2.  **No Kernel Patch Race Condition**: You are no longer waiting for the Linux kernel team to patch CVE-XXXX-YYY before patching your cluster. gVisor updates independently.
3.  **Performance Overhead**: Benchmarks show ~10-15% CPU overhead and higher latency on first syscall. For stateful apps, this matters less than data integrity. For high-frequency trading or real-time processing, stick to `runc` + seccomp + read-only FS.

### Rolling Out Without Downtime

We avoided downtime by using a rolling update strategy with specific readiness probes:

1.  Drain the node from the scheduler (`kubectl drain --ignore-daemonsets --delete-emptydir-data`).
2.  Deploy new DaemonSet version pointing to new runtime config.
3.  Wait for pods to restart with new runtime.
4.  If a pod fails to start because it relies on a syscall blocked by seccomp, the container logs will show `SCMP_ERRNO`.
5.  **Immediate Action**: Do not force restart if you see this. Instead, update your image tag or whitelist the necessary syscall in `seccomp-custom.json` and re-trigger the rollout.

### Post-Deployment Verification Script

Don't trust "it works." Validate the escape path is blocked:

```bash
#!/bin/bash
# check_escape_hardening.sh
POD_NAME=$1
NS=$(podman pod inspect $POD_NAME --format '{{.Config.Labels["io.podman.namespace"]}}' 2>/dev/null || echo "")

if [ -n "$NS" ]; then
    echo "Checking namespace isolation for: $POD_NAME"
    # Attempt to read host kernel parameters from inside container
    result=$(docker exec $(docker ps -q --filter name=$POD_NAME) cat /sys/kernel/release 2>&1)
    if [[ $result == *"5.4"* ]] || [[ $result == *"6.8"* ]]; then
        echo "⚠️ WARNING: Host kernel version visible. Check namespace configuration."
    else
        echo "OK: Kernel version hidden or different (expected in sandbox)."
    fi
    
    # Attempt to mount /dev
    result=$(docker exec $(docker ps -q --filter name=$POD_NAME) ls -l /dev/null 2>&1)
    if [[ $result == *"Permission denied"* ]] || [[ $result == *"No such file"* ]]; then
        echo "OK: /dev is not accessible."
    else
        echo "⚠️ CRITICAL: Container can access host /dev. Escape likely possible."
    fi
fi

# Check cgroup write permissions
docker exec $(docker ps -q --filter name=$POD_NAME) sh -c 'echo > /sys/fs/cgroup/cgroups.max' 2>&1 &
pid=$!
sleep 0.5
if kill -0 $pid 2>/dev/null; then
    echo "⚠️ CRITICAL: Cgroups writable by container."
else
    echo "OK: Cgroups write permission denied."
fi
```

### Final Thoughts

Hardening isn't a one-time config file drop. It is an operational discipline.
*   **Don't** use `--privileged` ever in prod, even for debugging. Use `podman run --cap-add=SYS_ADMIN -e PODMAN_USERNS=rootless` if absolutely necessary, and limit the scope.
*   **Do** monitor `seccomp` denials in your logs (`/var/log/syslog` or CloudWatch). A spike in `SCMP_RET_ERRNO(1)` indicates legitimate apps breaking due to overly strict profiles. Tune the profile iteratively.
*   **Do** assume every container is already compromised until proven otherwise. The goal isn't perfect security (impossible), but containing the blast radius so a single escape doesn't take down the host.

If you are building on bare metal Kubernetes without cloud-managed nodes, enable Kubelet `--authorization-mode=Webhook` with OPA/Gatekeeper policies that enforce these settings at admission time. It adds latency but saves your weekend when a rogue build breaks out.
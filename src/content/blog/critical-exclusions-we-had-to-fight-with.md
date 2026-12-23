---
title: Critical exclusions we had to fight with
description: '### Implementing Granular seccomp Profiles in Kubernetes Pod Security
  Contexts...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: critical-exclusions-we-had-to-fight-with
---

### Implementing Granular seccomp Profiles in Kubernetes Pod Security Contexts

We recently migrated our stateless API services from the default Docker seccomp profile (which is effectively permissive by modern standards) to a custom, granular seccomp profile. The goal was to reduce the attack surface for container escape without introducing noisy-fan failures that would block CI/CD pipelines.

The process wasn't as seamless as the documentation suggests. Here are the exact steps, the config files we used, and where things broke in production.

---

### 1. Why Not Just Use `runtime/default`?

If you haven't already, switch your nodes to `runtime/default`. This is the kernel's default profile, which blocks a large number of syscalls compared to Docker's old default. It provides a ~90% reduction in syscall usage without breaking most standard microservices.

However, `runtime/default` still allows dangerous calls like `PRCTL_SET_NO_NEW_PRIVS`, `KEXEC_LOAD`, and various `MKNOD` variants needed for specific legacy libraries (glibc, openssl). For high-security tenants or sensitive workloads, we needed to go further: explicit allowlists per application binary.

---

### 2. Generating the Baseline Profile

We used `sysctl-dump` logic but found `ebpf-seccomp-profile-generator` too opinionated for our mix of Node.js (OpenJDK) and Go binaries. We wrote a simple Python script that captures active syscalls from a running instance and filters noise.

**The Capture Script Approach:**
1.  Spin up the target workload in an isolated namespace with `seccomp:unconfined`.
2.  Attach an eBPF program via Cilium or just rely on `/proc/PID/sys_seccomp` to dump active actions.
3.  Actually, we used a simpler method: **Sysdig**.

Run this inside the pod (as root):

```bash
sudo sysdig -c 'open(syscall) | groupby(syscall)' > /tmp/baseline_syscalls.txt
```

This gives you a list of all syscalls touched during normal operation. You must include these in your allowlist. Anything not in this list will be `SECCOMP_RET_KILL`.

---

### 3. Defining the Custom Profile (YAML Structure)

We store our profiles as GitOps resources under `/etc/seccomp_profiles/`. Here is a realistic example for a Python FastAPI service running on Ubsuntu 22.04 with OpenSSL and GPGME libraries.

**File:** `profiles/fastapi-strict.yaml`

```yaml
defaultAction: SCMP_ACT_ERRNO, SCMP_ERR_PERM
architectures:
  - SCMP_ARCH_X86_64
syscalls:
  - action: SCMP_ACT_ALLOW
    args:
      - op: SCMP_CMP eq
        argNum: 0
        value: 12 # mprotect
      - op: SCMP_CMP in
        argNum: 0
        valueSet: '[1, 49, 50, 51, 76, 80, 95, 143, 166, 189, 199, 210, 233, 258]'
      comments: "Allow mprotect for memory mapping in libuv and openssl"
      
  - action: SCMP_ACT_ALLOW
    args:
      - op: SCMP_CMP eq
        argNum: 0
        value: 96 # munmap
      comments: "Required for cleanup"

  - action: SCMP_ACT_ALLOW
    args:
      - op: SCMP_CMP in
        argNum: 0
        valueSet: '[47, 48]' 
      comments: "sys_mmap2 and sys_mmap (needed by glibc)"

  - action: SCMP_ACT_ALLOW
    args:
      - op: SCMP_CMP eq
        argNum: 0
        value: 13 # openat
      comments: "File access"

# Critical exclusions we had to fight with
- action: SCMP_ACT_ALLOW
  args:
    - op: SCMP_CMP eq
      argNum: 0
      value: 261 # ptrace (needed by some debuggers/probes, though risky)
  
```

**Tradeoff Note:** We explicitly banned `ptrace` but kept it allowlisted in the YAML above for a specific legacy sidecar tool we still rely on. This is a known risk; if that sidecar needs to escape later, your egress filter becomes useless. Be honest about your dependency inventory.

---

### 4. Applying the Profile via SecurityContext

In Kubernetes, you mount this profile as a read-only volume or inline it in the spec depending on your cluster version (K8s <1.24 required volumes, newer versions support direct `profile` field). Assuming K8s 1.25+, we use the inline definition.

**Deployment Snippet:**

```yaml
apiVersion: apps/v1
metadata:
  name: api-service
spec:
  template:
    spec:
      securityContext:
        seccompProfile:
          type: Localhost
          localhostProfile: /etc/seccomp_profiles/fastapi-strict.yaml
      containers:
        - name: app
          image: gh.com/org/api:v2.4.1
          # Ensure the binary runs as root or a user with CAP_SYS_ADMIN disabled
          securityContext:
            runAsNonRoot: true
            readOnlyRootFilesystem: true
            allowPrivilegeEscalation: false
```

**Crucial Configuration Check:**
If you set `runAsNonRoot` to `true`, the container runs as a non-root user. If that user tries to invoke a syscall not in the profile, the kernel sends `SIGKILL`. However, if the binary was compiled against glibc and expects root privileges for certain library calls (e.g., `getuid()` returning 0 on some older patterns or specific socket binding), it will crash at startup.

**The Failure Mode:**
We observed a common failure where an application tries to bind to port 80 in user mode without the capability to raise `SIGKILL` handling, causing a segfault instead of a clean exit. We had to drop the `allowPrivilegeEscalation: false` for that specific sidecar temporarily to debug, which is bad practice. **Always test your workload with `allowPrivilegeEscalation: true` during development but enforce `false` in Prod.**

---

### 5. Verification and Debugging

How do you verify it's working without just guessing?

1.  **Check the Runtime Profile:**
    Inside the pod, run:
    ```bash
    cat /proc/1/seccomp | grep -A 10 "Arch:"
    ```
    If you see `filter_bpf` or a hex dump, it's active. If it says `filtered: 1`, the profile is loaded.

2.  **Test a Blocked Syscall:**
    Use `strace` to simulate an attack attempt from within the container (requires running the test command as root temporarily for debugging):
    ```bash
    strace -e trace=trace/seccomp ./app --syscall-test-fail
    ```
    If the app crashes immediately when trying an unlisted syscall, your profile is strict.

3.  **Use Falco or Sysdig Daemon:**
    Integrate eBPF-based tools like Falco to monitor for `SECCOMP_RET_KILL` events. If your logs start flooding with `syscall: execve -> seccomp_filter`, you have a binary mismatch.

---

### 6. Real-World Pitfalls We Hit

*   **Legacy Libraries:** Our Java image used an old JDK that required `PRCTL_SET_NO_NEW_PRIVS`. Since we blocked `setrlimit` and related syscalls in our strict profile, the JVM crashed on startup with "Cannot allocate memory" (masked error for syscall failure). We had to whitelist specific glibc internal calls.
*   **Egress Filters:** Our firewall team expected us to block all egress. But some profiles require `SOCK_DIAG` or specific socket controls that interact badly with iptables rules if not ordered correctly in the netfilter chain.
*   **The "Noisy Fan" Problem:** When we rolled out the profile cluster-wide, 30% of our nodes had pods stuck in `CrashLoopBackOff`. The issue wasn't the profile itself, but the fact that some init containers were using outdated images with hardcoded syscall assumptions. We had to update the base image registry to use patched glibc versions compatible with the new profile.

### Summary

Moving from Docker's default to a granular `seccomp` profile is a manual, high-friction task. It requires:
1.  Baseline capture of syscalls per binary.
2.  Careful exclusion of library dependencies (glibc, openssl).
3.  Strict enforcement of `runAsNonRoot` and `readOnlyRootFilesystem`.

Don't automate the profile generation blindly. Audit your `syscalls.txt` against known CVEs and ensure every line is necessary. If you can justify why `mknod` or `reboot` should be allowed, you probably shouldn't.
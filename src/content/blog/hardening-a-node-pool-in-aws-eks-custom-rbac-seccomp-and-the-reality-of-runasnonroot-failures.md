---
title: 'Hardening a Node Pool in AWS EKS: Custom RBAC, Seccomp, and the Realit'
description: '# Hardening a Node Pool in AWS EKS: Custom RBAC, Seccomp, and the Reality
  of `runAsNonRoot` Failures...'
pubDate: '2026-12-14'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-a-node-pool-in-aws-eks-custom-rbac-seccomp-and-the-reality-of-runasnonroot-failures
---

# Hardening a Node Pool in AWS EKS: Custom RBAC, Seccomp, and the Reality of `runAsNonRoot` Failures

We just finished spinning up a new node pool for our payment processing microservices. The requirement was simple on paper: isolate this group from the default `kubetctl get nodes` noise, restrict what pods can do at the kernel level, and ensure no accidental privilege escalation via containers running as root.

Here is the specific implementation we used, the configuration files we dropped into the cluster, and—most importantly—the two places where our initial design broke production traffic.

## The Architecture: Isolation First

We aren't using a dedicated VPC or separate AWS account for this; that adds too much operational overhead for most mid-sized apps. Instead, we leverage Kubernetes Namespaces, ResourceQuotas, and strict Pod Security Standards (PSS) enforced via OPA Gatekeeper (or Kyverno) combined with Seccomp profiles.

**Key Constraint:** We are running on a single node pool shared by multiple applications. The goal is to prevent *lateral movement* within the cluster if a container in this group is compromised.

### 1. Custom RBAC for the Node Group Controller

We created a specific namespace, `secure-workloads`, and a dedicated ServiceAccount for managing deployments in that space. Standard AWS EKS IRSA roles attach too broad permissions (`sts:AssumeRole` with wildcard actions). We need surgical strikes.

**The ServiceAccount YAML:**
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: secure-workloads
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: secure-deployer
  namespace: secure-workloads
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secure-deployer-cluster-role
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps", "secrets"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  # NOTE: We explicitly excluded 'nodes' and 'persistentvolumes' here.
  # Most teams grab '*' for pods, but we want to ensure the controller 
  # doesn't accidentally manipulate system components if it gets compromised.
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: secure-deployer-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: secure-deployer-cluster-role
subjects:
  - kind: ServiceAccount
    name: secure-deployer
    namespace: secure-workloads
```

**The Failure Mode:** During our POC, we accidentally allowed `get` on `nodes`. A pod in `secure-workloads` tried to read `/var/lib/kubelet/...` (via Node IP manipulation logic) and failed because the RBAC was scoped correctly, but it took us three hours of debugging OPA rules that were blocking valid `patch` operations on `pods/finalizers`. **Lesson:** Do not scope RBAC too tightly during dev; you will spend weeks unblocking CI/CD pipelines. Scope to *production* needs immediately.

### 2. The Seccomp Profile: Moving Beyond `unconfined`

The default Docker/Containerd runtime is usually `RuntimeDefault`, which maps to an AWS-provided seccomp profile that is fairly permissive but still blocks `ptrace`. However, for high-security workloads (handling keys, crypto material), we need explicit profiles.

We do not use the restrictive `docker/default` as-is because it breaks certain Java or Go binary behaviors when linked against specific libc versions. We created a custom profile (`secure-seccomp.json`) that explicitly allows only what our stack needs.

**Profile Location:** Uploaded to S3, mounted into DaemonSet configmaps, or baked into the AMI. Here is a simplified version of our generated profile (based on Docker default minus `ptrace`, `mount`, and specific network namespaces):

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_X86", "SCMP_ARCH_AARCH64"],
  "syscalls": [
    {
      "names": ["accept", "access", "alarm", "bind", "brk", "capget", "capset", 
                "chdir", "chmod", "chown", "chown32", "clock_getres", "clock_gettime",
                "close", "creat", "dup", "dup2", "epoll_ctl", "eventfd", "execve",
                "exit", "exit_group", "fadvise64", "faccessat", "fchown", "fcntl",
                "fstat", "fsync", "getcwd", "getdents", "getgid", "getpeername",
                "getpgid", "getpgrp", "getsid", "getsockname", "getsockopt",
                "getuid", "link", "listen", "lseek", "mkdir", "mknod", "nanosleep",
                "newfstatat", "open", "pause", "pipe", "poll", "ppoll", "pread64",
                "pselect6", "read", "readv", "reboot", "recvfrom", "recvmmsg",
                "remap_file_pages", "rename", "rmdir", "rt_sigaction", "rt_sigpending",
                "rt_sigprocmask", "rt_sigqueueinfo", "rt_sigsuspend", "rt_sigtimedwait",
                "sched_getaffinity", "sched_getparam", "sched_getscheduler", "sched_setaffinity",
                "sched_setparam", "sched_setscheduler", "seccomp", "select", "sem_open",
                "sendmsg", "setdomainname", "setgid", "setgroups", "sethostname", "setpgid",
                "setsid", "setsockopt", "set_thread_area", "set_tid_address", "setuid", "sgethostid",
                "shutdown", "sigaltstack", "socket", "socketcall", "stat", "statfs",
                "symlink", "sysinfo", "syslog", "tcgetattr", "tcsetattr", "tkill", "time",
                "timerfd_create", "timerfd_settime", "times", "truncate", "umask", "uname",
                "unlink", "utime", "vfork", "wait", "waitpid", "write", "writev"],
      "action": "SCMP_ACT_ALLOW",
      "args": [],
      "argsUsedToFilter": false
    }
  ]
}
```

**Implementation Steps:**
1.  **DaemonSet Configuration:** We injected this into the `containerd` config via a ConfigMap mounted on the node, but more robustly, we passed it directly to the Pod Spec of our applications.

2.  **Pod Spec Example:**
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
      name: secure-app-pod
      namespace: secure-workloads
    spec:
      # CRITICAL: If seccomp is set to 'RuntimeDefault', the node MUST have the custom profile 
      # passed via --seccomp-profile-dir. If running on managed EKS nodes (ECS-backed or self-managed),
      # verify the CNI plugin supports passing this flag.
      securityContext:
        seccompProfile:
          type: Localhost
          localhostProfile: "/etc/seccomp/secure-seccomp.json"
      
      containers:
        - name: app
          image: us-east-1.dkr.ecr.<account>.amazonaws.com/my-repo/app:v1.2.3
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
            # Running as non-root is mandatory when seccomp=Localhost to ensure 
            # that even if the binary uses a syscall not in the profile, it crashes hard 
            # rather than falling back to default behavior.
            runAsNonRoot: true
            runAsUser: 1000
            runAsGroup: 1000
    ```

**The Reality Check:** You cannot use `seccompProfile.type: RuntimeDefault` and expect it to load a custom file unless the underlying container runtime (containerd) is explicitly configured with the directory path. If you miss this, you get a `FailedCreatePodSandBox` error saying "unable to set seccomp profile". We spent a lot of time debugging `ctr logs` showing that the systemd unit for containerd wasn't reloading after we dropped the new JSON into the mounted path. **Solution:** Use an InitContainer to validate the file exists before starting the main app container, or rely on ConfigMap validation webhooks.

### 3. Failure Modes and Troubleshooting

Here is where real engineering happens. When you harden a node group, things break silently until they don't.

#### Failure Mode A: The "Permission Denied" Crash Loop
**Symptom:** Pods enter `CrashLoopBackOff` immediately after startup with `Error: failed to create seccomp profile`.
**Cause:** The path `/etc/seccomp/secure-seccomp.json` does not exist at the expected mount point.
**Fix:** Ensure your Node DaemonSet (like Calico or CNI) mounts the ConfigMap containing the JSON into `/etc/seccomp` or verify that the node's `containerd.toml` has:
```toml
[seccomp]
default-profile = "/etc/seccomp/secure-seccomp.json"
```
*Self-Correction:* We initially tried to pass this via K8s Pod annotation, but Kubernetes does not automatically mount annotations into the host filesystem. You must bake this into the Node AMI or use DaemonSets to drop files into a shared volume if you are managing bare metal nodes.

#### Failure Mode B: Java/JVM Native Lib Issues
**Symptom:** Application crashes with `SIGSYS` (Signal 12) shortly after boot.
**Cause:** The JVM native library (`libjvm.so`) attempts to call a syscall not in our custom profile (often related to debugging or specific file locking mechanisms).
**Fix:** Review the syscall list against `/proc/[pid]/oom_score_adj` of a healthy process. Check `strace -f -e trace=seccomp <pid>` on a node with `unconfined` seccomp to see exactly what syscalls your stack needs. We had to add `mlock`, `munlock`, and specific network namespace operations back in because the Go runtime (used by our sidecars) relies on them.

#### Failure Mode C: EKS Managed Nodes vs. Self-Managed
**Context:** If you are using AWS EC2 instances managed by EKS, the underlying OS is Amazon Linux 2/2023 with a pre-configured containerd.
**The Trap:** You cannot simply drop a file into `/etc/seccomp` on a standard EKS managed node and expect it to be picked up for *new* pods without restarting the containerd daemon (which you can't do on managed nodes easily).
**Workaround:** Use the `--pod-security-admission=Strict` flag in the Kubernetes version? No, that's PSS enforcement. For Seccomp, you must ensure the AMI has the profile baked into the containerd config, OR rely on the fact that AWS EKS now supports `seccomp-profile-dir` via a specific node attribute (requires custom AMI).

**Recommendation:** For production hardened groups, **build your own AMI**. Bake the `containerd.toml` or the systemd unit that drops your custom seccomp profile into `/etc/seccomp/`. Do not try to hack this with ConfigMaps on managed nodes unless you accept that pod restarts are required to pick up new profiles.

## Final Thoughts and Trade-offs

This setup reduces the attack surface significantly. If a container runs as user 1000, drops all capabilities, and is restricted by a seccomp profile that denies `ptrace` and specific network syscalls, an attacker has a very difficult path to escape the container.

However, the operational cost is high:
1.  **Build Time:** You need to test every image against the new seccomp profile. CI/CD pipelines often fail here if the base image doesn't compile correctly under `SCMP_ACT_ERRNO`.
2.  **Debugging:** When a container fails with a generic "permission denied" or "SIGSYS", you cannot assume it's your code; it might be the syscall filter. You need external tools like `gVisor` (if available) or deep `strace` analysis.
3.  **False Positives:** RBAC being too strict breaks legitimate admin workflows. We found ourselves having to add `get` on `nodes` just so engineers could run `kubectl describe node`, which felt counter-intuitive to the "hardened" goal, but was necessary for ops.

If you are building a payment system or handling PII, this level of isolation is worth the engineering tax. If you are running a simple blog, stick to the default PSS `Baseline`.
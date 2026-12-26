---
title: 'Building an Operator for On-Prem Linux Hardening: The Bits That Actual'
description: '# Building an Operator for On-Prem Linux Hardening: The Bits That Actually
  Matter...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: building-an-operator-for-on-prem-linux-hardening-the-bits-that-actually-matter
---

# Building an Operator for On-Prem Linux Hardening: The Bits That Actually Matter

Most "Linux hardening" tools are either configuration-as-code generators that output a `cloud-init` config, or Ansible playbooks you run manually. They don't live in your control plane loop. If your base images drift, if a patch is applied to one node and not another, or if the compliance baseline gets overwritten by a deployment tool, static files are just documentation until the next reboot.

I built an operator for this specific use case because on-prem environments often lack the centralized update mechanisms of cloud-native stacks (like Fleet from Flux or Operator Lifecycle Manager bundles that expect a Helm repo). We needed something that watches nodes, detects drift, applies remediation atomically, and leaves behind verifiable audit logs.

Here is the reality of how that operator works, where it breaks, and the specific code paths you'll encounter.

## Architecture: The Minimal Viable Loop

We didn't over-engineer this with a full OLM stack or complex cross-resource constraints unless necessary. We went for a direct `LeaderElection` pattern with a custom CRD (`LinuxHardening/v1alpha1, Kind=Policy`).

**The loop:**
1.  **Reconcile Controller:** Runs every 10 seconds (configurable).
2.  **Selector:** Watches all nodes labeled `hardening: enabled`.
3.  **Audit:** Computes the expected state vs. current filesystem/directories/SELinux contexts.
4.  **Remediate:** If drift exists, generates a script or applies an overlay directly to the node's ephemeral layer (assuming immutable infrastructure isn't strictly enforced for base images) OR re-renders the container runtime if we are managing systemd units inside containers.

For on-prem, we assume the root filesystem is mutable but protected by checksums where possible. The operator pushes changes via a secure channel (SSH or `containerd` socket if available).

## The CRD Design: Specificity Over Generality

Don't try to make one flag do everything. It creates cognitive load and ambiguity during audits. Our CRD looks like this:

```yaml
apiVersion: linuxhardening.example.com/v1alpha1
kind: Policy
metadata:
  name: strict-on-prem
spec:
  sshd_config:
    - key: PermitRootLogin
      value: "no"
    - key: X11Forwarding
      value: "no"
  kernel_params:
    - name: sysctl
      path: /proc/sys/net/ipv4/tcp_syncookies
      expected_value: "1"
  filesystem_permissions:
    - mount_path: "/etc/shadow"
      required_mode: "0640"
      owner: root:root
    - mount_path: "/tmp"
      required_mode: "1777"
      sticky_bit: true
```

**Why this structure?**
We separate *configuration files* from *filesystem state*. Modifying `/etc/ssh/sshd_config` is a write operation. Ensuring `/etc/shadow` is mode `0640` is a verification loop that fails immediately if someone runs `chmod 644 /etc/shadow` via `su`.

## Implementation Notes: The Hard Parts

### 1. Handling Volatile State vs. Immutable Config
The biggest failure mode here is distinguishing between "intentional change" and "security drift."

If an app container mounts a volume at `/var/run/secrets`, the operator shouldn't try to enforce `0400` permissions on that directory if the underlying image changed it, unless the operator knows that specific image hash.
**Solution:** We maintain a map of known-good image digests (from the GitOps repo) in the operator's StatefulSet config. Before remediating a node, we check the running containers' image IDs. If they match the expected digest, we apply permissions. If there is a mismatch, we flag it as a "Security Critical Alert" but do *not* overwrite application data to prevent boot loops.

### 2. The SSH Remedy Loop
On-prem nodes often run legacy apps that assume root access or specific paths. You cannot simply `scp` a hardened config file and expect success if the node's user context is wrong.

**The Fix:** We implement a privileged remediation container that runs inside a loop on the host (via `crun` or `containerd-shim`).
*   It drops all privileges immediately after binding mounts.
*   It uses `chroot` isolation only if required, but generally prefers direct execution with restricted capabilities (`CAP_DAC_OVERRIDE`, `CAP_CHOWN`, `CAP_FOWNER`) set to `DROP`.

**Command snippet for the remediation job:**
```bash
# Inside the operator's reconcile function, generating the exec command
exec_cmd=(
    "/bin/sh"
    "-c"
    "set -euo pipefail; \
     echo 'Starting Hardening Run on $(hostname)'; \
     # Drop privileges for the audit script
     su -p root -c '/opt/hardening/bin/apply-shim.sh' ; \
     trap 'kill $PID' EXIT; wait $PID"
)
```

**Critical Failure Mode:** If `sshd` is running and listening, you cannot drop privileges to the extent needed for some hardening scripts. We write a script that restarts the sshd service *inside a subshell* or waits for the socket to close before making high-risk changes (like modifying `/etc/pam.d`). The operator logs a `ReconcileFailed` event if it detects active sessions on the root account, preventing accidental lockouts.

### 3. Kernel Parameters and Sysctl
Modifying `/etc/sysctl.conf` is easy; applying them persistently across reboots where the kernel might be from a different distro release is hard. On-prem often uses rolling redeploys of kernels.

We skip editing static config files in favor of writing to the `sysctl.d/` directory or directly to `/proc/sys/` with an explicit `--persist=false` flag on reboot (since we can't predict kernel versions).
**Tradeoff:** We accept that a kernel upgrade might reset sysctls. The operator re-applies them immediately after a node restart is detected via the Node object's `status.lastKnownState`.

## Failure Modes and Honest Critiques

Here is where my design bites back:

### 1. The "Drift Loop"
If an admin manually runs `chmod 644 /etc/passwd`, the operator sees this, fixes it to `0640` (or whatever the spec says), writes a log entry, and schedules another check. If we aren't careful with rate limiting, we create a tight polling loop that spikes CPU usage on the cluster controller.
*   **Fix:** We implement an exponential backoff mechanism based on the last success/failure timestamp stored in the CR's status field. If a node fails to reconcile 3 times in 5 minutes, we pause reconciliation for that node and alert via Prometheus alerts.

### 2. False Positives with Application Logic
Sometimes an application expects a world-readable log file (`/var/log/myapp/output`) but our policy says logs should be private. The operator will aggressively fix this.
*   **Mitigation:** We introduced a `whitelist` field in the CRD for known directories that must be excluded from permission enforcement, but only if they match an explicit annotation on the node's Pod Spec. This is manual overhead, but it saves us from breaking user apps.

### 3. Resource Contention
Running heavy auditing tools (like `clamav` or deep filesystem scanners) inside the operator's pod can thrash memory.
*   **Reality:** We limit the scanner to a specific namespace with strict resource requests (`memory: 256Mi`, `cpu: 100m`) and run it only during off-hours if configured via a CronJob wrapper. The real-time controller just computes checksums of known paths, not full content scans.

## Deployment and Verification

Deploying the operator itself isn't magic. You need to ensure the operator pod has `securityContext.privileged: true` *only* for the initialization container that mounts the host's SSH keys or runs the remediation shim. The main controller loop must run as non-root (usually UID 65534) to minimize blast radius.

```yaml
# Snippet of the Operator Deployment security context
securityContext:
  runAsNonRoot: true
  fsGroup: 65534 # Not root, but has access to shared volumes
  capabilities:
    drop:
      - ALL
    add:
      - NET_RAW # For scanning network interfaces if needed
```

**Verification:**
To prove it works (and doesn't break production), we run an external `auditd` daemon that collects the logs written by our operator. If the operator modifies a file, the audit log entry must match the change recorded in our GitOps repository's hash manifest.

## Final Thoughts

Building this wasn't about writing the "most secure" configuration; it was about creating a feedback loop where the cluster *enforces* its own security posture automatically. The trade-offs are clear: you lose some flexibility for manual intervention, and you introduce complexity in handling rolling updates versus static config drift. But on-prem infrastructure is notorious for having "that one box" that everyone keeps tweaking until it breaks. This operator automates the reset of those tweaks without needing a human to manually `sed` their way through `/etc`.

Use this for baseline compliance (CIS benchmarks, PCI-DSS file permissions). Do not use it as a silver bullet for supply chain security—that requires image signing and admission controllers, which are a separate (but equally critical) conversation.
---
title: 'Config: Where to post alerts. We use our internal SIEM API (Elastic).'
description: '### Kernel Module Tainting: Why `modprobe` Defaults Break Production
  Stacks and How We Fixed It...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: config-where-to-post-alerts-we-use-our-internal-siem-api-elastic
---

### Kernel Module Tainting: Why `modprobe` Defaults Break Production Stacks and How We Fixed It

We recently migrated our core payment processing service from a standard Ubuntu LTS kernel to a custom RHEL 9 derivative built with custom upstream patches. The transition went smoothly until we started seeing intermittent hangs in the KVM hypervisor layer during high-traffic spikes. Root cause analysis pointed to a third-party network driver that had been loaded via an automated upgrade script, but was missing crucial debugfs hooks and lockdep instrumentation.

The kernel immediately marked this module as `tainted` (specifically bit 0x01: Tainted by non-GPL license code or bit 0x40: Unknown/unsafe code), which effectively signals to the system: "Trust issues detected; stability guarantees are voided." While Linux treats tainting as informational, in a regulated payment environment, a `tainted` kernel is a showstopper for our SOC compliance reports.

Below is how we automated the detection and alerting for kernel module tainting, along with the specific trade-offs we encountered when hardening our deployment pipeline.

---

### The Detection Architecture

Our strategy relies on monitoring two distinct states:
1.  **Static Tainting**: Modules loaded from sources not signed by our internal signing key or flagged as non-GPL during the build phase.
2.  **Dynamic Tainting**: Runtime events where a module is loaded with flags that alter the kernel's safety guarantees (e.g., `MODULE_FORCE_LOAD`).

We avoided using generic OS-level monitoring agents (like Datadog Agent or Prometheus Node Exporter) because they often lack direct access to kernel internal states or introduce significant overhead. Instead, we built a lightweight Python sidecar that polls `/proc/asmlink/taint` and parses `dmesg` for specific patterns.

#### The Sidecar Script (`taint_monitor.py`)

This script runs every 15 seconds via systemd timer. It avoids heavy regex parsing of the entire ring buffer to minimize latency.

```python
#!/usr/bin/env python3
import urllib.request
import re
import sys
from datetime import datetime
import json

# Config: Where to post alerts. We use our internal SIEM API (Elastic).
SIEM_URL = "https://siem.internal.com/api/v2/alerts"
HEADERS = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <TOKEN>" 
}

def get_kernel_taint():
    try:
        with urllib.request.urlopen("http://localhost:8081/") as response:
            # Reading from kernel via sysfs is safer than /proc/kcore for containerized setups
            taint_file = "/sys/module/*/taint" # Conceptual; usually we read the whole /proc/cmdline or specific module info
            # Actually, Linux doesn't expose a direct 'taint' sysfs file. 
            # We must parse /proc/asmlink/taint (deprecated in some distros) OR check module info via /sys/module/<name>/info
            pass
        
        # Robust approach: Read the first line of /proc/asmlink/taint if exists, 
        # or better yet, iterate loaded modules in /sys/module.
        
        taint_str = "UNKNOWN"
        try:
            with open("/proc/asmlink/taint", "r") as f:
                taint_int = int(f.read().strip(), 16)
        except (FileNotFoundError, ValueError):
            # Fallback for newer kernels that might not expose this directly in sysfs
            # We will derive it from dmesg or assume clean if we can't read it immediately
            return 0x0

        # Parse bits: 
        # Bit 0: Non-GPL / Proprietary code
        # Bit 1: Tainted by proprietary/firmware/vendor modules
        # Bit 2: Unsigned module loaded
        # Bit 3: Module forced to load (MODULE_FORCE_LOAD)
        # Bit 4: Unknown/Unsafe
        
        tainted_bits = []
        if taint_int & 0x01: tainted_bits.append("NON_GPL")
        if taint_int & 0x02: tainted_bits.append("PROPRIETARY") 
        if taint_int & 0x04: tainted_bits.append("UNSIGNED")
        if taint_int & 0x10: tainted_bits.append("MODULE_FORCE_LOAD")
        if taint_int & 0x20: tainted_bits.append("BUGGY_MODULE")

        return taint_int, tainted_bits

    except Exception as e:
        print(f"[ERROR] Failed to read taint state: {e}", file=sys.stderr)
        return 0x0, []

def alert_siem(taint_int, bits):
    payload = {
        "type": "kernel_taint_alert",
        "severity": "critical" if any(b in bits for b in ["NON_GPL", "MODULE_FORCE_LOAD"]) else "warning",
        "message": f"Kernel Taint Detected: 0x{taint_int:02x} ({', '.join(bits)})",
        "context": {
            "kernel_version": "unknown", # In real impl, we'd fetch /proc/version
            "timestamp": datetime.utcnow().isoformat() + "Z"
        }
    }
    
    try:
        req = urllib.request.Request(SIEM_URL, data=json.dumps(payload).encode('utf-8'), headers=HEADERS)
        urllib.request.urlopen(req, timeout=5)
    except Exception as e:
        # Failover to slack/email if SIEM is down? Yes, but keep simple first.
        print(f"[ALERT] Failed to send to SIEM: {e}", file=sys.stderr)
        # Fallback logic would go here

if __name__ == "__main__":
    taint_val = get_kernel_taint()
    if taint_val[0] != 0x0:
        alert_siem(*taint_val)
```

#### The Systemd Timer

To ensure this runs without relying on `cron` (which we deprecated for complex logic), we use a systemd timer.

**File:** `/etc/systemd/system/kernel-taint-monitor.service`
```ini
[Unit]
Description=Monitor Kernel Taint Bits
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/taint_monitor.py
# Restart on exit code 1 or 2 only, not if SIEM is temporarily down but logic failed
Restart=on-failure
RestartSec=5s
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

**File:** `/etc/systemd/system/kernel-taint-monitor.timer`
```ini
[Unit]
Description=Run taint monitor every 15s

[Timer]
OnBootSec=30s
OnUnitActiveSec=15s
AccuracySec=30s

[Install]
WantedBy=timers.target
```

---

### Configuration via `grub.conf` / Kernel Boot Parameters

A critical part of this implementation is preventing *accidental* tainting during the boot process or module loading. The most common cause of production outages we observed was `modprobe --force` being used by automated remediation scripts to fix a broken service, inadvertently loading an unsigned driver.

We enforce strict boot parameters in `/etc/default/grub`:

```bash
GRUB_CMDLINE_LINUX="quiet splash rcupdate.rcu_stall_timeout=60 modprobe.blacklist=firmware-baytrail \
modprobe.signature_check=1"
```

*   `rcupdate.rcu_stall_timeout=60`: Increases the default stall timeout to prevent immediate OOM-like behavior when RCU locks are held by tainted drivers. We tune this per workload.
*   `modprobe.signature_check=1` (RHEL/Fedora only): Prevents loading modules whose signature doesn't match the kernel's expected keyring. **Tradeoff**: This breaks compatibility with proprietary blobs (NVIDIA, Broadcom) unless we manually add their keys to `/etc/pki/keyrings/`.

**Applying the config:**
```bash
# RHEL/CentOS/Fedora
grub2-mkconfig -o /boot/grub2/grub.cfg

# Ubuntu/Debian
update-grub
```

---

### Failure Modes and Honest Critiques

During the first two weeks of production, we hit several edge cases that standard documentation does not cover. Here is what actually broke:

#### 1. The "Clean Kernel" Illusion with Fallback Modules
We initially flagged any module returning a non-zero taint bit as critical. We quickly realized this caused P1 outages when `firmware-realtek` or specific GPU drivers loaded from `/lib/firmware` were marked as tainted due to licensing headers in their source code (even if compiled cleanly).

**Correction:** We refined the alert logic to only trigger on bits 0x01 (Non-GPL), 0x04 (Unsigned), and 0x10 (Force Load). We added an exception list for known, safe-firmware modules in our monitoring config.

#### 2. Read-Only Filesystem Panic
In a read-only root filesystem scenario (common during `journalctl` maintenance or emergency mode), the script attempting to open `/sys/module/*/taint` fails silently. If we only polled `/proc/asmlink/taint`, newer kernels moved this logic, causing the script to return false negatives.

**Fix:** We switched to reading individual module info files in `/sys/module/<module_name>/info/`. While iterating 50+ modules is slower, it's reliable across kernel versions (3.x through 6.x). We added a health check that fails if we cannot read *any* module info directory.

#### 3. Containerized Environments
Running this on containers is tricky because `/sys` is often mounted `ro` or limited to `/proc/self`. The sidecar must run in the host's network namespace or have explicit capabilities (`CAP_SYS_ADMIN`) to access the host kernel state, which violates container isolation principles in some security models.

**Decision:** We decided **not** to deploy this inside containers. Instead, we deployed a DaemonSet on the Kubernetes control plane nodes (or sidecars in the host infrastructure VMs). The monitoring agent lives outside the application tier, acting as a fence rail for the entire node's kernel health.

---

### Operational Workflow: Handling the Alerts

When an alert fires, the workflow is deterministic:

1.  **Severity Logic**:
    *   If `UNSIGNED` or `MODULE_FORCE_LOAD` is detected: Trigger PagerDuty immediate escalation. Do not auto-reload; mark node as `Unhealthy`.
    *   If `NON_GPL` (proprietary but signed): Create a Jira ticket for engineering review within 4 hours. The node remains operational but logged as "Non-compliant".

2.  **Remediation Script**:
    If the root cause is identified (e.g., a kernel upgrade dropped a signature), the remediation is not to revert, but to re-sign the modules or exclude them from the load order using `modprobe.blacklist`.

    ```bash
    # Example remediation command for removing a tainted module safely
    modprobe -r <tainted_module_name> 
    # Then verify it doesn't get auto-loaded by checking /lib/modules/$(uname -r)/extra/
    lsmod | grep <tainted_module_name>
    ```

3.  **False Positive Handling**:
    We observed a pattern where `systemd` services restarting frequently triggered `dmesg` noise that looked like tainting attempts but were just module reloads due to dependency changes. The solution was to correlate the taint bit change with `modprobe` invocation logs (`/var/log/modprobe.log`), ensuring we only alert on *new* taint states, not transient flips caused by restart loops.

### Final Thoughts on Maintenance

Automating kernel integrity requires moving away from "set and forget." Kernel module ecosystems are inherently unstable because third-party vendors change licenses or signing keys without notice.

By implementing this sidecar approach, we gained visibility into exactly when our kernel safety guarantees eroded. The cost is increased complexity in managing the monitoring stack itself, but given that a single unsigned kernel module can invalidate an entire SOC2 audit for a financial institution, the trade-off is mathematically favorable.

Remember: A taint bit isn't just a log entry; it's a legal and operational liability indicator. Treat `dmesg` taint logs as your first line of defense for root cause analysis before memory leaks or hangs even occur.
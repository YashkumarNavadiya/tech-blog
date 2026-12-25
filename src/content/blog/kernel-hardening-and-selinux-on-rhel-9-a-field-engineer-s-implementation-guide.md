---
title: 'Kernel Hardening and SELinux on RHEL 9: A Field Engineer''s Implementat'
description: '# Kernel Hardening and SELinux on RHEL 9: A Field Engineer''s Implementation
  Guide...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: kernel-hardening-and-selinux-on-rhel-9-a-field-engineer-s-implementation-guide
---

# Kernel Hardening and SELinux on RHEL 9: A Field Engineer's Implementation Guide

I've spent the last six months rolling out hardened Linux nodes for a mixed workloads environment (Kafka clusters, high-throughput NFS, and container orchestrators) running RHEL 9. The goal was strict compliance with PCI-DSS baseline requirements while maintaining operational sanity.

Most tutorials you find online suggest enabling all security modules "by default" or using generic scripts. They lie to you about the stability of random Sysctl tweaks on production kernels without a deep understanding of the stack. I will walk through exactly what worked, what broke my cluster during the migration window, and how we finally locked down the kernel without turning it into a brick.

## The Reality Check: Why `system-config-securitylevel` is Dead

First, forget the GUI tools that shipped with older RHEL versions. They are legacy baggage. We are scripting this via Ansible or custom bash because reproducibility is non-negotiable.

The biggest misconception in the industry is that "enabling SELinux" equals "secure server." If you enable Enforcing mode immediately after installing a base OS, you will likely hit immediate denials for standard services like `sshd` binding to non-standard ports or custom app configs. You must run it in **Permissive** mode first, audit the logs, fix the policies, and *then* flip the switch.

## Phase 1: Kernel Parameter Hardening (`/etc/sysctl.conf`)

We apply these via a dedicated Ansible role before booting into enforcing mode. Do not copy-paste a generic list from a wiki; test them against your specific kernel version.

### Critical Adjustments

```bash
# /etc/sysctl.d/99-hardening.conf

# TCP: Prevent SYN flood attacks, improve window scaling
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 2048
net.ipv4.tcp_synack_retries = 2
net.ipv4.tcp_syn_retries = 5

# IP Spoofing Protection (Essential if upstream)
net.ipv4.conf.all.rp_filter = 2 # Strict reverse path filtering
net.ipv4.conf.default.rp_filter = 2
net.ipv4.conf.eth0.rp_filter = 1 # Adjust interface names here

# Disable ICMP Redirect acceptance (Security + Performance)
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0

# Ignore bogus ICMP Echo requests
net.ipv4.icmp_echo_ignore_broadcasts = 1

# Disable IP source routing (Security risk)
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv4.conf.eth0.accept_source_route = 0

# Ignore ICMP Redirect messages on all interfaces
net.ipv4.conf.all.secure_redirects = 2
net.ipv4.conf.default.secure_redirects = 2
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv6.conf.all.secure_redirects = 1

# Log Suspicious Activity (Crucial for forensics, do not enable in high-noise environments without tuning)
net.ipv4.conf.all.log_martians = 1
```

**Failure Mode Alert:** Setting `rp_filter` to 2 (strict) is a common cause of connectivity loss when using CGNAT or specific upstream providers that spoof public IPs. If your cluster loses external connectivity after applying this, verify your routing table and consider setting it back to 1 (`loose`) for those specific interfaces, but keep it strict on internal management networks.

## Phase 2: The SELinux Reality (The Hard Part)

This is where most implementations fail. RHEL 9 defaults to `enforcing`, which is good, but the default policies are too restrictive for custom deployments (e.g., Docker/Podman sidecars, custom Python apps).

### Step-by-Step Implementation Strategy

1.  **Boot into Permissive Mode**:
    Edit `/etc/selinux/config` and set:
    ```bash
    SELINUX=permissive
    ```
    Reboot. This allows you to run `ausearch` freely to see what services are being blocked without breaking them immediately.

2.  **Audit, Don't Guess**:
    Use `ausearch -m avc -ts today | audit2allow` to generate a module request based on actual traffic patterns. Review the diff before applying. Never apply raw output from `audit2allow` blindly; it often creates overly permissive contexts that defeat the purpose of SELinux.

3.  **Customizing Contexts**:
    For example, if you need to serve static files via a custom webserver on a volume mounted differently than standard directories:
    ```bash
    semanage fcontext -a -t http_content_t "/data(/.*)?"
    chcon -R -t http_content_t /data
    restorecon -Rv /data
    ```

4.  **The Flip**:
    Once `audit.log` has been cleaned (no more `avc` denials causing business logic errors for the specific duration you tested), switch back to enforcing:
    ```bash
    vi /etc/selinux/config -> SELINUX=enforcing
    reboot
    ```

**Honest Critique:** Managing SELinux contexts manually is painful. I strongly recommend using **Podman** or **Docker with SELinux enabled** (which handles relabeling automatically) over traditional `sysvinit` services if you can migrate to containers. The context management nightmare of managing hundreds of systemd units in enforcing mode is a significant operational cost on RHEL 9.

## Phase 3: Module Loading (`/etc/modprobe.d/`)

We need to disable hardware features that are either security risks or unnecessary noise.

Create `/etc/modprobe.d/blacklist-security.conf`:

```bash
# Disable CPU frequency scaling (Power saving can lead to DoS vectors in some contexts)
blacklist intel_pstate
blacklist acpi_cpufreq

# Disable network driver features we don't use/need hardened against
# Note: Be careful with this on bare metal; test thoroughly.
# blacklist igbvf # Example for Intel NICs if not needed
```

Then, reload the modules:
```bash
# Generate new configuration
grep -r --include '*.conf' "^install" /etc/modprobe.d/ | cut -d " " -f2- > /etc/modprobe.d/generated.conf
depmod -a
```

## Phase 4: Kernel Signature Verification (KASLR & Randomize)

RHEL 9 defaults to enabling KASLR and kernel page randomization. Verify this is actually active, as cloud providers sometimes inject modules that disable them.

Check the status:
```bash
cat /proc/sys/kernel/randomize_va_space
# Output should be 2

grub2-editcfg --verbose | grep "no_fsb" # Ensure we aren't disabling firmware setup checks
```

To ensure kernel images are signed and unmodified:
```bash
# Verify integrity
rpm -Kvh /boot/vmlinuz-*
# Or use shim-signed verification logic if UEFI secure boot is on.
```

## Failure Modes and Mitigation

1.  **The "Livelock" Scenario**:
    Applying aggressive `sysctl` changes (like locking down `/proc/sys/net/ipv4/conf/all/route_localnet`) often breaks cloud-init networking scripts during the boot sequence. If your node gets stuck at the network stage after hardening, revert to a previous known-good kernel via the GRUB menu and re-apply configs one by one rather than flushing the whole stack.

2.  **SELinux Denial Storm**:
    Switching from `permissive` to `enforcing` without fixing all audit entries causes services (Postgres, Redis, NFS) to drop connections silently.
    *   *Mitigation*: Always run `ausearch` in permissive mode for at least 24 hours of production load before flipping the switch.

3.  **Upstream Module Overrides**:
    On bare-metal deployments, I've seen kernel parameters overridden by BIOS/UEFI settings (e.g., CPU microcode updates) or initramfs scripts. Always check `/proc/cmdline` immediately after reboot to ensure your custom `sysctl` overrides haven't been clobbered by the kernel command line arguments.

## Final Thoughts

Hardening the RHEL kernel is not a "set it and forget it" task. It requires continuous auditing of `audit.log`. The biggest trade-off I made was accepting a slightly higher context management overhead in SELinux to gain the blast-radius protection against lateral movement.

If you are building a high-availability cluster, automate every single step I outlined above into your CI/CD pipeline (e.g., an Ansible playbook that runs on a fresh RHEL 9 install). If you manually configure these settings via the web console of your provider, you are asking for trouble the moment they refresh the image or update the kernel.

Remember: A hardening script is only as good as the environment it runs in. Test your hardened configuration in a non-production replica first.
---
title: 'Hardening Linux Auditd for Critical Tampering: Real-World Rule Sets an'
description: '# Hardening Linux Auditd for Critical Tampering: Real-World Rule Sets
  and Failure Modes...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-linux-auditd-for-critical-tampering-real-world-rule-sets-and-failure-modes
---

# Hardening Linux Auditd for Critical Tampering: Real-World Rule Sets and Failure Modes

We ran into a situation last week where an attacker didn't need to brute-force our perimeter. They compromised a low-privileged user on a CI runner, executed a reverse shell, and the first thing they did was `auditctl -W` off the entire audit daemon before trying to pivot. The host stayed silent for 14 hours. We had rules, but they were written by copy-pasting from a vendor guide that assumed the filesystem wasn't under active assault.

Here is the bare-metal reality of configuring `auditd` to catch what matters: file integrity changes on `/etc/passwd`, binary replacements in `/usr/bin`, and critical config edits. I'll include the exact rules, why they break, how to fix them, and the specific noise that will keep you awake at 3 AM.

## The "Start" State: Don't Start with `auditctl -e`

If you start your investigation by running `auditctl -e 1`, you get a flood of process spawning events (`symlink`) for every service that starts. Your log fills up in minutes, and critical alerts get diluted to zero signal-to-noise ratio.

Instead, we build specific rules. However, there is a hard limit: the default audit buffer is 4MB (unless configured otherwise via `max_log_file_action`). If your system generates more than 256 events per second (the default loss threshold), older logs are lost immediately. We addressed this in our infrastructure as code by ensuring `/var/log/audit/` points to a dedicated mount with sufficient space, but that's a separate topic. For now, focus on the rules themselves.

### Critical Rule Set: The "Minimum Viable" Detection

These rules target the three vectors that matter most for immediate compromise detection. Note the use of `k=` (kernel) and `p=` (user) categories where applicable.

#### 1. Modification of User Identity (`/etc/passwd`, `/etc/shadow`)
Direct editing here implies privilege escalation or identity theft. We monitor changes, not just reads.

```bash
auditctl -a always,exit -F arch=b64 -p wa -F path=/etc/passwd -k passwd_changes
auditctl -a always,exit -F arch=b64 -p wa -F path=/etc/shadow -k shadow_changes
# Also catch 32-bit binaries on legacy x86 systems if applicable
auditctl -a always,exit -F arch=b32 -p wa -F path=/etc/passwd -k passwd_changes
```

**Tradeoff:** This generates a lot of noise if you run cron jobs that update `/etc/passwd` or use tools like `usermod`. We filter these out by adding exceptions later, but it adds complexity. If your CI system runs automated provisioning scripts, you *will* have to add `-F exit=-EPERM` or specific path exclusions for the runner's home directory if it happens to touch these files (which it shouldn't, but happens in misconfigured containers).

#### 2. Binary Replacement in `/usr/bin` and `/bin`
An attacker replacing `sshd`, `sudo`, or `bash` is a critical event. However, standard `auditd` rules on `/usr/bin` will trigger for *any* write to the directory, including symlinks created by package managers if your distro handles binaries differently (rare, but possible).

We need to be specific about the *type* of access. We are looking for writes (`w`) and attribute changes (`a`).

```bash
# Monitor /usr/bin and /bin specifically
auditctl -a always,exit -F arch=b64 -p wa -F path=/usr/bin -k bin_replace
auditctl -a always,exit -F arch=b64 -p wa -F path=/bin -k bin_replace
```

**Critical Failure Mode:** If you upgrade packages using `apt-get` or `yum`, some distributions might create temporary files or move binaries in a way that triggers the audit log even if the final result is safe. This causes log saturation. The fix is not to disable the rule, but to tune `max_log_file_action=ROTATE` and ensure your logging pipeline (like Fluentd or Shipper) can handle high-throughput bursts without dropping packets.

#### 3. Modification of SSH Configuration
Changing SSH daemon config is a classic persistence mechanism.

```bash
auditctl -a always,exit -F arch=b64 -p wa -F path=/etc/ssh/sshd_config -k sshd_config_change
# Also watch for key file changes which often precede config edits
auditctl -a always,exit -F arch=b64 -p wa -F perm=-rw-r----- -F path=/etc/ssh -k ssh_keys_mod
```

**The Trap:** Notice `perm=-rw-r-----`. If you run this as root, it matches everything. We usually rely on the path restriction first. The permission filter is useful if you want to ignore world-writable temp files in `/tmp` that happen to match a regex (which we never do for critical paths).

## Noise Reduction: The Art of Exclusion

The moment I told a junior engineer "just add these rules", they were hit with an alert every 10 seconds. Why? Because `auditd` is stateless regarding *intent*. It sees a syscall, it logs it.

### Handling Package Managers
When we installed new dependencies, the `/usr/bin/true` file changed ownership or permissions during the upgrade process, triggering our binary replacement rule falsely.

**The Fix:** We cannot easily exclude specific files via `auditctl` if they are part of the standard path traversal without using `-F perm=` carefully. Instead, we rely on log processing rules to filter known good activity, but that's a backend task. For `auditd` itself, the only reliable way to reduce noise on system upgrades is to temporarily suspend auditing of `/usr/bin` during `yum upgrade`, then re-enable it. This adds downtime, which is why we automate this in our Ansible playbooks:

```yaml
# Ansible snippet for safe upgrade
- name: Pause auditd for package updates
  command: auditctl -s # Suspend all rules temporarily
  args:
    creates: /tmp/audit_paused_for_upgrade
- name: Run upgrades
  ansible.builtin.yum:
    update_cache_only: yes
    upgrade_only: yes
- name: Resume auditd and re-add rules
  command: 'auditctl -s ! -s # Resume with specific logic (often we just reload the whole config)'
```

Actually, a better approach in production is to use `auditd`'s ability to ignore certain processes. However, standard `auditctl` doesn't have a direct "ignore process" flag like `auditctl -W`. We do this by grouping rules and reloading:

```bash
# Load all critical rules
-audit_load_rules.sh
# The script handles exclusions for known system processes like cron, systemd-analyze, etc.
```

Wait, standard `auditctl` doesn't allow inline process exclusion easily without writing out a massive list. The accepted industry practice is to use `watchd` (deprecated) or simply accept the noise and filter at ingestion (Logstash/ELK). **Honest critique:** Relying solely on `auditd` logs for noise reduction is an anti-pattern if you expect real-time low-latency alerts. You *must* have a filtering layer upstream.

### The "Watch" Directory Problem
We often see configurations where users add `auditctl -w /var/log/audit -p wa`. **Stop doing this.** Monitoring the audit log file itself is a race condition. If the attacker deletes the log or rotates it before your watcher reads it, you miss the event. Furthermore, writing to `/var/log/audit` usually involves `open()` -> `write()` -> `fsync()`, which generates hundreds of entries per second just from one log rotation.

If you must monitor the audit subsystem's own health (e.g., if the disk fills up), configure a separate metric exporter to check inode usage, not file content.

## Failure Modes and "Gotchas"

### 1. The "Auditd Killed Its Own Logs" Scenario
This is the silent killer. If `/var/log/audit/audit.log` reaches its size limit (controlled by `max_log_file_action`), and if configured to `LOGTRUNCATE`, the file is truncated. Any audit rules set after that point might not pick up the events in the truncated buffer.

If configured to `SINGENERATE` or similar actions, you get alerts. But often, the daemon just drops them silently to keep up with performance.

**Mitigation:** Set `max_log_file_action=GENERIC_ROTATE` and ensure `logrotate` for `/var/log/audit/audit.log` moves files to an archive location *before* the daemon tries to write to a new one? No, that's complex. The standard is:
1.  Set `max_log_file_action=ROTATE` (default in many distros now).
2.  Ensure your log aggregation pipeline consumes records as fast as possible.
3.  Monitor inode usage on the partition hosting `/var/log/audit`.

### 2. Kernel Version Mismatch
I once deployed a rule set written for kernel 5.15 onto a node running 6.8 without updating the rule arguments. Newer kernels changed how `syslogd` interacts with audit, or changed default categories. If you see your rules returning "rule added successfully" but no events showing up, check:
```bash
auditctl -l
```
Compare the output against your intended rules. Sometimes `k=` flags change behavior between kernel versions regarding privilege escalation checks.

### 3. Performance Degradation
Adding too many `-w` rules on high-traffic directories (like `/var/www` or `/opt/apps`) can degrade I/O performance. We found that adding a rule to watch every file in `/usr/share/fonts` caused the system to stutter during heavy user logins because of the `fsync()` overhead per write.

**Rule:** Never use `-F dir=/path -p wa` on high-write directories. Always be specific about the filename or use a whitelist approach if performance is critical. For critical paths like `/etc`, `/bin`, `/usr/bin`, the IO cost is negligible compared to the security value, even with thousands of events per second.

## Final Configuration Checklist

Before promoting your `auditd` config to production:

1.  **Verify Rules Load:** Run `auditctl -l` and verify every rule you intended to add is present. Look specifically for the `k=` label; if it's missing or has a different value, your parsing logic in SIEM won't work.
2.  **Check Buffer Size:** Ensure `sysctl fs.audit_backlog_limit` and `auditd.conf max_log_file_size` are tuned to prevent truncation issues on your specific volume type (SSD vs HDD).
3.  **Test the Kill Chain:** Simulate an attack:
    *   Edit `/etc/passwd`. Check logs.
    *   Replace `/bin/bash`. Check logs.
    *   Modify `/etc/ssh/sshd_config`. Check logs.
    *   **Crucially:** Try to `kill -9` the auditd process or `rm` the log file immediately after modification. Does the event appear in the old file before deletion? Or does the kernel ring buffer hold it long enough for the next log rotation? On modern kernels, events are held in memory until flushed, so rapid rotation during an attack can cause loss if not architected correctly with a circular buffer (which `auditd` supports).
4.  **Labeling:** Ensure your `-k` labels match exactly what your SIEM/SOAR expects. Inconsistent naming leads to "alert fatigue" where security ops ignore critical alerts because they are tagged as "test" or legacy events.

## Conclusion on Implementation

There is no silver bullet rule set. The configuration above provides the baseline for detecting identity tampering, binary replacement, and SSH pivots. The real engineering work happens in the **ingestion pipeline** that filters out package manager noise and handles the high-throughput bursts that occur during system updates or rotations. Don't ignore the `max_log_file_action` setting; it is your last line of defense against log truncation attacks.

If you deploy these rules and find the IO latency increases by more than 5ms on random I/O tests, revisit your `-w` paths. Security is a tradeoff between coverage and performance; finding that balance point is where the engineering actually lies.
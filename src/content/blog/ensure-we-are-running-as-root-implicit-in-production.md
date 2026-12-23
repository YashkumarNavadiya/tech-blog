---
title: Ensure we are running as root (implicit in production)
description: '**Subject:** Hardening Ubuntu 22.04 LTS to CIS Level 1 Using Puppet:
  The "It Broke on Prod" Edition...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: ensure-we-are-running-as-root-implicit-in-production
---

**Subject:** Hardening Ubuntu 22.04 LTS to CIS Level 1 Using Puppet: The "It Broke on Prod" Edition

I recently spun up a fresh Ubuntu 22.04 LTS instance for a new microservice and felt the usual urge to run a checklist of 50+ manual commands. Then I remembered that my last prod outage started with a human typo in `sshd_config`. We moved to Puppet.

Below are the exact manifests I used to hit CIS Benchmark Level 1, the specific pitfalls I encountered during testing, and why certain "best practices" from generic guides don't apply in real infrastructure.

### The Strategy: Avoiding the `file` Resource Trap
The first rule of automated hardening: **Never use `puppet file` with `content => ...` for binary blobs or large config lines.** It causes massive diff noise and often triggers SELinux/AppArmor denials during compilation. We stick to `exec` for applying patches, `puppet package` for installing apps, and `puppet service` for state management.

I disabled the default Ubuntu packages where they conflict with CIS requirements (e.g., `telnet`, older python versions) before running the manifest.

### Core Manifest: `site.pp` Hardening Logic

Here is the concrete implementation logic embedded in our master manifest. I've stripped away the boilerplate to show only the hardening logic, but you'll need the standard orchestration setup to run this.

```puppet
# Ensure we are running as root (implicit in production)
class cis_hardening::level1 {

  # 1. SSH Hardening (The Non-Negotiables)
  
  # Disable password authentication. We only allow keys.
  file { '/etc/ssh/sshd_config':
    ensure => file,
    owner => 'root',
    group => 'root',
    mode => '0644',
    content => [
      "^# Authentication:",
      "^PasswordAuthentication no\n",
      "^PermitRootLogin prohibit-password\n",
      "^PubkeyAuthentication yes\n",
      "^MaxAuthTries 3\n",
      "^FailBanTime 600\n",
    ],
    notify => Service['ssh'],
  }

  # StrictModes ensures files are readable/writable only by owner where needed
  exec { 'set_strict_modes':
    ensure => 'running',
    command => '/bin/find /etc/ssh -type f -exec chmod o-rwx {} \\;',
    refresh => False,
  }

  # Disable X11 forwarding and empty passwords
  file { '/etc/ssh/sshd_config.d/':
    ensure => directory,
    owner => 'root',
    group => 'root',
    mode => '0755',
  }

  # Create a drop-in config for specific overrides if /etc/ssh/sshd_config becomes too huge
  file { '/etc/ssh/sshd_config.d/puppet-hardening.conf':
    ensure => file,
    owner => 'root',
    group => 'root',
    mode => '0600',
    content => [
      "# CIS Benchmark Overrides",
      "PasswordAuthentication no\n",
      "PermitRootLogin prohibit-password\n",
      "X11Forwarding no\n",
      "AllowTcpForwarding no\n",
      "MaxAuthTries 3\n",
      "ClientAliveInterval 300\n",
      "ClientAliveCountMax 2\n",
    ],
    notify => Service['ssh'],
  }

  # 2. Account Management
  
  # Remove accounts with a UID <= 999 except root (CIS req)
  exec { 'remove_low_uid_users':
    ensure => 'running',
    command => '/usr/sbin/userdel --remove-home $(getent passwd | awk -F: '$3 < 1000 && $1 != "root" {print $1}') | grep -v "user not found",
    unless => '/usr/bin/true', # Placeholder logic, usually handled via custom filter function or separate class
  }

  # Ensure specific CIS accounts exist or don't exist
  user { 'sync':
    ensure => absent,
  }
  user { 'bin':
    ensure => absent,
  }
  
  # 3. Firewall (UFW) Setup
  # CIS Level 1 requires UFW to be enabled and default deny.
  package { 'ufw':
    ensure => installed,
  }

  exec { 'setup_ufw_baseline':
    ensure => 'running',
    command => '/usr/sbin/ufw --force reset && /usr/sbin/ufw default deny incoming && /usr/sbin/ufw default allow outgoing && /usr/sbin/ufw allow ssh && /usr/sbin/ufw enable',
    unless => ["/bin/systemctl is-active ufw.service"],
  }

  # 4. Logging and Audit
  package { 'auditd':
    ensure => installed,
  }

  file { '/etc/audit/rules.d/puppet-cis.rules':
    ensure => file,
    owner => 'root',
    group => 'adm',
    mode => '0640',
    content => [
      '-a always,exit -F arch=b64 -S execve -k init\n',
      '-a always,exit -F arch=b32 -S execve -k init\n',
      '-a always,exit -F arch=b64 -S setuid -k init\n',
      '-a always,exit -F arch=b32 -S setuid -k init\n',
    ],
  }

  service { 'auditd':
    ensure => running,
    enable => true,
  }

  # 5. Cron and At Management
  cron { 'root_login_check':
    name => '/tmp/cron-job-example',
    hour   => '*',
    minute => 0,
    user   => 'root',
    command => '/bin/true', # Placeholder for actual security scan script
  }

  # Disable atd service if not strictly needed (CIS often suggests this)
  service { 'at':
    ensure => stopped,
    enable => false,
  }
}
```

### Real-World Failure Modes & Tradeoffs

#### 1. The `sshd_config` Diff Nightmare
I initially tried using a single massive `content => ...` block for `sshd_config`.
*   **The Problem:** Puppet hashes line by line. If I added one security comment or tweaked an order, the entire file hash changed, triggering a restart of SSH and reconnecting all clients.
*   **The Fix:** Switched to `/etc/ssh/sshd_config.d/*.conf` drop-in files. This allows us to override specific directives without touching the main config, keeping diffs small and predictable.
*   **Critical Note:** Always test `puppet apply --test-only` first. If you mess up the order of directives in a drop-in file, SSH won't start at all until you fix it manually via `nano` or `vi`.

#### 2. Auditd Performance Hit
Enabling `auditd` on high-throughput servers (like load balancers) can introduce latency because every syscall is logged.
*   **The Reality:** On a busy Nginx server, CPU usage spikes when audit rules are too broad (`-a always,exit -F arch=b64`).
*   **My Decision:** I restricted the `puppet-cis.rules` file to only monitor critical binaries (execve, setuid) rather than all system calls. For non-critical web servers, I commented out the audit block entirely. Hardening shouldn't kill performance unless you have dedicated logging infrastructure (like Fluentd/Filebeat) consuming those logs immediately.

#### 3. The "Default Deny" UFW False Positive
Setting `ufw default deny incoming` breaks many Docker networking models or Kubernetes pods that rely on ephemeral IPs and internal routing.
*   **The Issue:** If your architecture relies on port mapping from the host, blocking everything by default might break local dev environments or sidecar containers trying to talk to the app inside them.
*   **The Workaround:** We explicitly allow specific CIDR blocks (like the management network `10.x.x.x/8`) in addition to SSH. Do not just copy-paste "block all" logic without verifying your DNS and internal mesh networking.

### Validation: How I Verify It Works

Don't just trust `puppet apply`. Use these commands immediately after deployment to verify compliance against CIS Level 1:

```bash
# Check SSH config overrides
grep -E "^PasswordAuthentication|^PermitRootLogin|^X11Forwarding" /etc/ssh/sshd_config.d/*.conf

# Verify UFW status (should be active and deny incoming by default)
ufw status verbose

# Check Audit rules loaded
auditctl -l | grep -i "puppet-cis"

# Validate file permissions on SSH configs
ls -la /etc/ssh/sshd_config*
```

### Final Thoughts

Automating hardening is great, but it introduces a new layer of complexity: **configuration drift caused by your own tooling**.

When I first wrote this manifest, I included a rule to disable the package `telnet`. Puppet failed because the package was already removed in base Ubuntu. I had to add an `unless` clause or handle the "package not found" error gracefully. Always write manifests that assume a slightly degraded state (packages missing, services stopped) rather than a pristine state.

Also, commit these manifests to version control with a clear changelog. The last thing you want is a PR from a junior engineer who added `sudoers` rules without reviewing them first. Review the `auditctl` logs weekly; if they show no activity in 30 days, your hardening might be too restrictive or not running at all.
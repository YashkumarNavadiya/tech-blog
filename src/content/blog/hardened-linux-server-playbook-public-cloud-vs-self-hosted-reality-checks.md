---
title: 'Hardened Linux Server Playbook: Public Cloud vs. Self-Hosted Reality C'
description: '# Hardened Linux Server Playbook: Public Cloud vs. Self-Hosted Reality
  Checks...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: hardened-linux-server-playbook-public-cloud-vs-self-hosted-reality-checks
---

# Hardened Linux Server Playbook: Public Cloud vs. Self-Hosted Reality Checks

I spent three years managing a hybrid infrastructure where one team spun up EC2 instances via Terraform and another maintained bare-metal racks in an on-prem datacenter. The hardening playbook isn't a monolith; it's two distinct documents with different constraints, failure modes, and operational costs. Below are the implementation notes, exact configs, and the messy realities of applying them.

## 1. The Baseline Reality

Before writing a single line of script, you need to understand your attack surface model.
- **Public Cloud (AWS/GCP/Azure):** You do not control the hypervisor or the physical network hardware. Your firewall is software-defined (Security Groups/NSGs). If you misconfigure the Security Group to allow `0.0.0.0/0` on SSH, AWS will not save your ticket from the attacker; they only see the breach later.
- **Self-Hosted:** You control the physical switch and router. However, you are often constrained by ISP peering limits and legacy hardware that might not support modern encryption specs (e.g., TLS 1.3 offloads) without kernel patches.

**The Golden Rule:** Never trust the root shell of a fresh install, regardless of the environment.

## 2. Public Cloud Implementation Notes

### The "No Root Login" Constraint
Cloud providers generally disable root access by default on new instances. Relying on this is bad practice because cloud images change; tomorrow's image might have it enabled for debugging purposes.

**Implementation:**
Use `sudo` with a non-root user immediately after boot.

```bash
# Step 1: Create the admin user
adduser sysadmin

# Step 2: Grant full sudo access (without password for automation, or configure /etc/pam.d/sudo)
# WARNING: In production self-hosted envs, password auth is usually required. 
# In cloud automation (Ansible/Cloud-init), key-based sudo is standard.
usermod -aG wheel sysadmin

# Step 3: Disable root login in sshd_config
sed -i 's/#PermitRootLogin prohibit/PermitRootLogin prohibit/' /etc/ssh/sshd_config
sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
```

**Critical Failure Mode:** The "Cloud Init" Override.
Many cloud images run `cloud-init` which overwrites `/etc/cloud/cloud.cfg`. If you don't disable `cloud-init`, it will attempt to reconfigure SSH or update packages after every reboot, potentially rolling back your hardening changes if the cloud provider's update mechanism is aggressive.

**Action:** Edit `/etc/cloud/cloud.cfg` and ensure `system_info` and `datasource_list` are handled carefully, or simply ignore the default post-install scripts and use `cloud-init` configuration files (`/var/lib/cloud/instances/<id>/user-data`) to apply your hardening state idempotently.

### Security Group Hardening
You cannot rely solely on `ufw` or `firewalld` in public cloud. The AWS Security Group (or equivalent NSG) is the first line of defense.

**Bad Config:** Allowing 0.0.0.0/0 on port 22 just to get the connection in for a script.
**Good Config:** Restrict SSH/TLS to your corporate IP ranges or VPC CIDR blocks only. If you need internet access, allow outbound `0.0.0.0/0` but restrict inbound strictly.

```bash
# Apply OS-level firewall as a second layer (Defense in Depth)
apt-get update && apt-get install -y ufw

ufw default deny incoming
ufw default allow outgoing
ufw allow from YOUR_CORPORATE_CIDR to any port 22
ufw allow from ANY to any port 443 # Allow HTTPS globally, SSH only internally
ufw enable
```

*Self-Correction:* I initially thought `ufw` was redundant in cloud. It isn't. If the AWS console gets compromised or you need to isolate a specific EC2 instance for legal hold while keeping others up, the OS firewall provides that granular control without modifying IAM policies.

### Container Runtime Hardening (Docker/Podman)
In public cloud, you likely run containers. Do not use `docker.sock` mounting unless absolutely necessary for debugging.

```yaml
# /etc/docker/daemon.json
{
  "userns-remap": "default",
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "live-restore": true,
  "default-shim": "/usr/bin/runhcs-shim", 
  "selinux-enabled": true
}
```

**Tradeoff:** SELinux in `Enforcing` mode on public cloud often conflicts with older CloudFormation or ARM-based instance types (Graviton) if the kernel version isn't explicitly patched for that architecture. I switched to `Permissive` on AWS Graviton2 instances due to frequent false positives from network name resolution libraries, but kept it `Enforcing` on x86 in my own datacenters.

## 3. Self-Hosted Implementation Notes

### Hypervisor Blindness
On bare metal or VMs on your own hardware, the hypervisor (KVM, ESXi) is often unpatched for days or weeks. You cannot assume it is secure.

**Action:** If running KVM with libvirt, ensure `qemu-system-x86_64` has the `-cpu host,caps+pcid=off` flag to mitigate Spectre/Meltdown on older VMs, though newer kernels handle this automatically. Check `/proc/cpuinfo` for the "Speculative Store Bypass" mitigation status; if missing, you are on an old kernel or a locked-down cloud image that hides the info.

### Network Perimeter vs. Host Hardening
In self-hosted environments, your firewall is physical (Cisco/Ubiquiti/Juniper). The host `iptables`/`nftables` becomes secondary but crucial for segmentation between VMs.

**Config:** Use `nftables` over `iptables`. It's faster and handles sets better.

```bash
# Generate nftables ruleset based on ipset lists (dynamic)
cat <<EOF > /etc/nftables.conf
table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;
        
        # Allow established connections
        ct state established,related accept
        
        # Drop invalid packets immediately
        ct state invalid drop
        
        # SSH only from management network CIDR (defined in ipset)
        ip saddr @mgmt_cidr tcp dport 22 counter accept
        ip saddr @mgmt_cidr udp dport 53 counter accept # Allow DNS for internal tools
        
        # Drop everything else from outside DMZ
        ct state new ip protocol icmp drop
    }
    
    chain forward {
        type filter hook forward priority 0; policy drop;
        ip saddr @internal_network tcp dport 80 counter accept
    }
}
EOF

nft -f /etc/nftables.conf flush
nft -f /etc/nftables.conf apply
```

**Failure Mode:** If you update the kernel on a self-hosted node, `netfilter` rules might break if you didn't pin your specific kernel version in `GRUB_CMDLINE_LINUX`. Always back up `/proc/config.gz` before an upgrade.

### Package Management and Supply Chain
In self-hosted envs, you often use rolling updates (Debian Testing/Unstable). This is a recipe for breakage. I enforce **Freeze Policy**: No package upgrades on production nodes without a 2-week window where the system is offline for maintenance.

**Automation Note:** Use `ansible` or `puppet`. Do not do this manually. Manual SSH sessions leave dangling processes and exposed ports.

```yaml
# Ansible Task Example: Ensure only critical security packages are updated
- name: Update critical packages only
  apt:
    upgrade: 'dist'
    state: 'present'
    autoremove: true
    allow_downgrade: false
    with_items:
      - linux-image-generic
      - linux-headers-generic
      - openssl
      - libssl1.1 # Legacy, consider migration
```

*Critique:* This is brittle. If a critical CVE affects a library not in the `dist` list (e.g., a specific python-pip package installed by a custom app), this playbook fails to patch it. The solution: Maintain an internal POC (Patch of Care) repository where you backport security fixes for proprietary binaries and push them via git-lfs or similar before running the update.

## 4. Common Failure Modes & Honest Critiques

### The "One-Off" Script Trap
Both teams wrote one-off bash scripts to harden nodes:
`./hard-node.sh > /dev/null 2>&1`
This is forbidden in production. These scripts are non-idempotent. Run them twice? They might fail or make the server worse (e.g., setting a config file that was already changed by a previous run).
**Solution:** Use Infrastructure as Code (IaC). Ansible plays with `register:`, `changed_when`, and `check_mode`. Verify changes in `dry-run` mode first.

### The SSH Key Management Nightmare
Public Cloud: We use AWS Systems Manager Parameter Store or HashiCorp Vault for keys. If we rotate a key, every EC2 instance needs to pull the new config. Automation handles this.
Self-Hosted: I initially tried putting public keys in `/root/.ssh/authorized_keys`. **Big mistake.** If you log out of root or the server reboots and SELinux resets permissions, you lock yourself out.
**Fix:** Use a dedicated jump host (bastion) with short-lived certificates. Disable password auth entirely. If you must allow local admin access on self-hosted for rescue operations, use `sudo` groups strictly managed by LDAP/Active Directory, not loose SSH keys.

### Monitoring Blindness
Hardening without logging is useless.
- **Public Cloud:** Enable CloudTrail (AWS), Stackdriver Audit Logs (GCP), or Azure Activity Logs. Forward logs to a separate S3 bucket/GCS bucket/VNet peered storage account *immediately*. Do not trust the instance's local `rsyslog` or `journalctl` to be available during an audit.
- **Self-Hosted:** Ship all logs (dmesg, syslog, auth.log) to a centralized SIEM (Elasticsearch/Graylog/Splunk). Ensure `/var/log/auth.log` is immutable (`chattr +i /var/log/auth.log`) once rotated or symlinked to a read-only partition to prevent attacker overwriting their traces.

### The "Root" Persistence Issue
On many hardened systems, `root` can still execute commands via specific kernel parameters if not audited.
Check: `ls -la /etc/security/limits.conf`
Ensure there are no weird entries allowing root unlimited CPU time or memory which can lead to DoS conditions even with limited user access.

### Final Reality Check
There is no perfect hardening playbook. The difference between public cloud and self-hosted is not the *commands*, but the **enforcement mechanism**.
- In Cloud, enforcement is external (IAM/Security Groups) + internal (`ufw`).
- In Self-Hosted, enforcement is physical/network hardware + internal (`nftables`) + strict patching cycles.

If you copy-paste my scripts without understanding the `network` topology of your specific environment, you will likely open a hole where your perimeter firewall is missing. Always run `netstat -tuln` and `ss -xpt` after any config change to verify only necessary ports are listening.
---
title: /etc/iptables/rules.v4
description: 'We secured our Proxmox 8 cluster last night, but I''m going to be blunt:
  the default `pveproxy` configuration is not enough for production environments handling...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: etc-iptables-rules-v4
---

We secured our Proxmox 8 cluster last night, but I'm going to be blunt: the default `pveproxy` configuration is not enough for production environments handling PII or sensitive workloads.

Below are the exact rules, scripts, and failure modes we encountered during the migration from a public internet-exposed node to an air-gapped management plane.

### The Baseline: Don't Trust `ipset` or "Allow All"
Proxmox installs a pre-configured iptables chain that often allows everything on specific ports (8006, 8007, 443) from any source. In our initial setup, we saw a spike in failed SSH brute-force attempts against the node's public IP before we even locked down the web UI.

**Immediate Action:** We disabled the default "accept" rules for non-essential ports and switched to explicit `INPUT` chain policies of `DROP`.

#### 1. Locking Down Network Interfaces
Assume your management interface is `vmbr0` (usually eth0) and storage/cluster traffic uses a separate VLAN or bond. We bind the Proxmox kernel modules to specific namespaces if possible, but since Proxmox uses host namespaces for containers, we focus on IPtables.

Here is the hardened `/etc/iptables/rules.v4` structure we deploy via Ansible/SaltStack post-installation:

```bash
# /etc/iptables/rules.v4
*filter
:INPUT DROP [0:0]
:FORWARD DROP [0:0]
:OUTPUT ACCEPT [0:0]

# Allow loopback
-A INPUT -i lo -j ACCEPT
-A OUTPUT -o lo -j ACCEPT

# Allow established connections (stateful)
-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT

# --- PROXMOX EXPOSED SERVICES ---
# Only specific subnet ranges allowed for management (Replace 10.0.0.0/24 with your MGMT VLAN)
-A INPUT -p tcp --dport 8006 -m conntrack --ctstate NEW -s 10.0.0.0/24 -j ACCEPT # PVEAPI / WebUI (Port 8006 is unencrypted API fallback)
-A INPUT -p tcp --dport 8007 -m conntrack --ctstate NEW -s 10.0.0.0/24 -j ACCEPT # Proxmox GUI (Port 8007)
-A INPUT -p tcp --dport 443 -m conntrack --ctstate NEW -s 0.0.0.0/0 -j ACCEPT # HTTPS Management
# Note: We do NOT expose port 8005 (SSH). SSH is handled separately below.

# --- CLUSTER COMMUNICATION ---
# Proxmox cluster nodes talk over IPMI, ARP, and specific Proxmox ports.
# We allow traffic between known cluster nodes only. 
# WARNING: If you use multicast for discovery, this will block it unless you add the source/dest rules dynamically.
-A INPUT -p udp --dport 1674 -m conntrack --ctstate NEW -s 10.0.0.0/24 -j ACCEPT # Cluster Discovery

# --- SSH HARDENING ---
# Only allow SSH from specific jump hosts or bastion servers
-A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -s 192.168.100.0/24 -j ACCEPT 
# Reject everything else implicitly via default DROP policy

# --- PROXY AND CACHE ---
-A OUTPUT -d 172.65.150.2 (cloudflare) -p tcp --dport 443 -j ACCEPT # Update Proxmox repositories

COMMIT
```

**Critical Design Choice:** We removed the `--tcp-flags SYN,FIN,SYN-FIN` check initially, found it was causing false positives with certain legacy switch behaviors, but added strict Rate Limiting for new connections instead.

### Implementing Rate Limiting to Stop DDoS/Brute Force
A raw `DROP` is good, but a rate-limited `REJECT` or `DROP` is better for noise reduction without alerting attackers immediately that you are under attack. We use the `hashlimit` module.

Add this to your `INPUT` chain **before** the final DROP rule:

```bash
# Limit SSH connections per source IP (5 new connections every 30 seconds)
-A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m hashlimit \
   --hashlimit-name ssh_limit \
   --hashlimit-mode srcip \
   --hashlimit-upto 5/30 \
   -j ACCEPT
-A INPUT -p tcp --dport 22 ! -m hashlimit --hashlimit-name ssh_limit -j DROP

# Limit HTTP/WebUI access (Optional: Only if exposing 8007 to internet)
# If kept internal, you can remove this or adjust ports.
-A INPUT -p tcp --dport 8007 -m conntrack --ctstate NEW -m hashlimit \
   --hashlimit-name ui_limit \
   --hashlimit-mode srcip,dstport \
   --hashlimit-upto 10/60 \
   -j ACCEPT
```

### The "Multicast Discovery" Failure Mode
This is where most Proxmox cluster setups break silently. Proxmox relies on UDP multicast (239.0.0.1) and ARP broadcast for initial node discovery in a new cluster.

**The Problem:** If you apply the `DROP` policy too aggressively before joining the cluster, or if you have a firewall between nodes that drops multicast, you cannot discover nodes. You will get "Waiting for cluster members to sync" indefinitely.

**The Fix:**
You must temporarily allow multicast discovery *during* cluster formation, then switch to unicast-only communication once the cluster is stable. Alternatively, configure `proxy` settings in `/etc/pve/network/bridge.conf` to disable multicast discovery if your network topology doesn't support it (e.g., strict firewall between VLANs).

Command to force unicast mode only (if you control both nodes):
```bash
pvesm status # Verify storage is accessible before changing network rules
sed -i 's/multicast/unicast/g' /etc/pve/network/*.xml
# Then reboot or restart the proxy:
/etc/init.d/pveproxy reload
systemctl restart pvedaemon
```
*Critique:* This adds complexity to troubleshooting. If a node crashes and reboots, it tries to rediscover via multicast again. We kept multicast enabled on the `INPUT` chain but restricted to our specific subnet (10.0.0.0/24) as seen in the rules above.

### Handling IPv6
By default, Proxmox installs `pveproxy` with IPv6 support enabled if the OS supports it. Ignoring IPv6 leaves you vulnerable if your internal network uses dual-stack or IPv6-only segments (common in newer AWS/GCP VPCs or modern enterprise networks).

**Action:** Explicitly disable IPv6 forwarding if not needed, or secure the IPv6 INPUT chain.
```bash
# Add to /etc/iptables/rules.v4 (This file technically covers v4, so check rules.v6)
# In rules.v6:
*filter
:INPUT DROP [0:0]
...
-A INPUT -p tcp --dport 8007 -m conntrack --ctstate NEW -s fc00::/7 -j ACCEPT # Replace with your IPv6 subnet
```
If you leave the default Proxmox IPv6 rules alone, they often allow `::/0` (all IPv6 addresses) for port 8006/8007. We replaced these with specific subnet masks (`fc00::/12`) in `/etc/pve/firewall/iptables*.xml`.

### Self-Hosted Certificate Rotation
We rejected Let's Encrypt for the Proxmox node itself (port 443) because self-signed certs are acceptable for internal infrastructure, but public certs create unnecessary noise in SSL/TLS inspection logs if you use a downstream WAF.

However, we do rotate the `pveproxy` certificate automatically using an internal PKI. Here is the snippet to append to your startup script:

```bash
#!/bin/bash
# Generate new cert for proxmox web interface
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/pve/priv/cacert.pem \
  -out /etc/pve/dhparam.pem \
  -subj "/CN=proxmox.example.com/O=Corp Infra/C=US"

# Update the certificate used by the web server
cp /etc/pve/certs/proxmox-cert.pem /etc/pve/certs/old-proxmox-cert.pem 2>/dev/null || true

pveproxy reload
```

### Real-World Failure We Hit Last Month
We configured our firewall perfectly, but missed a configuration drift in one of the compute nodes. That node had an old Docker container running (legacy app) that needed to bind to `0.0.0.0:8443`.

Because we locked down port 8443 globally, the VM was stuck at "Creating network interface" until we realized the Docker daemon was trying to expose a port the host firewall rejected.

**Lesson:** Always check `/etc/pve/firewall/iptables*.xml` for rules generated by containers or LXC before applying global changes. We added a hook in our deployment script to flush and rebuild iptables *after* ensuring all VM/LXC network bridges are registered with `pvesh get /nodes`.

### Final Checklist Before Promoting Nodes to Production
1.  [ ] Run `iptables-save > /tmp/backup.rules` before every change.
2.  [ ] Verify `pveproxy status` returns "running" after reload.
3.  [ ] Confirm cluster sync: `pvecm status`.
4.  [ ] Test access from a *different* subnet than your management VLAN (simulate a user coming from outside the DMZ).
5.  [ ] Check `/var/log/daemon.log` for "IPTables error" messages indicating dropped legitimate traffic.

Don't copy-paste blindly. Adjust the source IP ranges (`-s`) in the rules to match your actual network topology. If you need SSH access for emergency rescue, ensure your jump hosts are whitelisted before locking down the rest of the world.
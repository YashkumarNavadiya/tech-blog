---
title: Hardening SSH and Fail2ban on a Debian Home Lab
description: Brute force attempts against SSH are inevitable if your home lab has
  a public IP or is reachable via port forwarding. Relying solely on `PermitRootLogin
  no
pubDate: '2026-12-09'
author: Yash
tags:
- securing
- home
- lab
- with
slug: securing-home-lab-with-fail2ban-and-ssh-key-restrictions
---

Brute force attempts against SSH are inevitable if your home lab has a public IP or is reachable via port forwarding. Relying solely on `PermitRootLogin no` isn't enough; you need to eliminate password authentication entirely and implement rate limiting at the kernel or application level. Below is the hardened configuration stack I use for my primary bastion host, including specific failure modes encountered during deployment.

## Prerequisites and Environment

*   **OS:** Debian 12 (Bookworm) / Ubuntu 24.04 LTS
*   **Kernel:** Linux 6.x+
*   **SSH Version:** OpenSSH 9.x+
*   **Access Requirement:** You must have a way to access the console (physical, IPMI, or VNC). If you lock yourself out of SSH without this, you need to reset the network card via hardware.

## Step 1: SSH Configuration Hardening

Before installing Fail2ban, configure OpenSSH to reject passwords. This reduces noise in logs and prevents trivial attacks.

Edit `/etc/ssh/sshd_config`. Ensure these lines are uncommented and set correctly:

```bash
PermitRootLogin prohibit-password
PasswordAuthentication no
PubkeyAuthentication yes
ChallengeResponseAuthentication no
UsePAM yes
X11Forwarding no
AllowTcpForwarding no
```

**Critical Warning:** Do not comment out `PermitRootLogin` entirely if you are using a user other than root, but set it to `prohibit-password`. If you make a typo here and restart SSH with the wrong config, you lose access. Always test changes by connecting via a different terminal session before restarting the service.

Reload the daemon without killing existing connections:
```bash
sudo systemctl reload ssh
```
*Note:* On some distributions, `systemctl restart ssh` is required if you change authentication methods. If you are testing on a new VM, use `restart`.

## Step 2: SSH Key Management

Generate an Ed25519 key pair (RSA is deprecated for new deployments).

```bash
ssh-keygen -t ed25519 -C "home-lab-user@local"
```

Copy the public key to your authorized_keys file on the server.

```bash
cat ~/.ssh/id_ed25519.pub | ssh user@<server-ip> 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
# Paste the key content here, then exit
```

Set strict permissions immediately after editing:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 600 ~/.ssh/id_ed25519.pub
chmod 644 ~/.ssh/authorized_keys
chown -R $USER:$USER ~/.ssh
```

**Failure Mode:** If `authorized_keys` permissions are set to `644` or `777`, SSH will ignore the file entirely. I see this often in tutorials where people use `chmod 644`. It must be `600` (or `644` if you trust the owner, but `600` is safer).

## Step 3: Installing Fail2ban

Fail2ban monitors logs and bans IPs that trigger suspicious activity.

```bash
sudo apt update
sudo apt install fail2ban -y
```

By default, Fail2ban creates a config in `/etc/fail2ban/jail.conf`. This is read-only. You must create `jail.local` to override it.

## Step 4: Configuring Fail2ban Jails (`/etc/fail2ban/jail.local`)

Create the file if it doesn't exist, then apply these settings:

```ini
[sshd]
enabled = true
port    = ssh
filter  = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 3600
findtime = 600
ignoreip = 127.0.0.1/8 <localnet>

[sshd-ddos]
enabled = true
port    = ssh
filter   = sshd-ddos
logpath  = /var/log/auth.log
maxretry = 1
bantime = 604800
findtime = 300
```

**Tradeoff Analysis:**
*   **`ban_time`:** I set this to 1 hour (`3600`). For a home lab, a permanent ban is often too aggressive if you are behind a NAT and the upstream provider blocks your IP temporarily. However, for production servers, I would increase this to `86400` (24 hours) or use an external blocklist service like Fail2Ban's own API integration with ipinfo.io.
*   **`ignoreip`:** This protects your local network from being banned by itself. Ensure `<localnet>` is defined in `/etc/fail2ban/jail.conf`. If it isn't, add `ignoreip = 192.168.0.0/16` (adjust to your subnet).

## Step 5: Action and Ban Mechanism

Fail2ban needs a way to ban IPs. The default action is often just logging. For a home lab, we want actual blocking.

In `jail.local`, ensure the action line looks like this:

```ini
action = iptables[name=SSH]; port,ssh; loglevel="notice"
```

If you are on RHEL/CentOS, use `firewallcmd`. For Debian/Ubuntu, `iptables` is standard. If you prefer not to manage iptables rules manually, ensure `iptables` is installed:

```bash
sudo apt install iptables -y
```

**Failure Mode:** If Fail2ban tries to ban an IP and `iptables` is not running or the service isn't allowed to execute commands (rare on Debian but possible in Docker containers), it logs an error. Check `/var/log/fail2ban.log`.

## Step 6: Debugging and Troubleshooting

### Scenario A: You Lock Yourself Out
You changed SSH config, restarted SSH, and now you can't connect.
1.  **Do not panic.** If you have a console (VNC or physical), log in there.
2.  Edit `/etc/ssh/sshd_config` to set `PasswordAuthentication yes` temporarily.
3.  Restart SSH: `sudo systemctl restart ssh`.
4.  Log back in via password, then revert to keys.

### Scenario B: False Positives from Automation
If you use Ansible or Terraform to deploy scripts that execute SSH commands (e.g., `ssh -o StrictHostKeyChecking=no root@target`), Fail2ban might ban your automation IP.
*   **Solution:** Add the automation IP range to `ignoreip`.
*   **Better Solution:** Configure the script to use a specific user key and ensure it doesn't trigger brute force patterns (like rapid retries on failure).

### Scenario C: Log Rotation Issues
If you rotate logs (`logrotate`) while Fail2ban is running, it might stop monitoring the old log file.
*   **Fix:** Ensure `logpath` in `jail.local` points to the current active log file. Debian uses `/var/log/auth.log`. If you use `rsyslog`, verify rotation doesn't move the file path unexpectedly.

### Scenario D: Ban Time Expiry
If your ban time is shorter than your ISP's DHCP lease or upstream block, you might get banned again immediately after unblocking.
*   **Fix:** Use a persistent ban mechanism (e.g., writing to `/etc/iptables/rules.v4`) or simply accept the temporary ban and wait it out. For home labs, I usually just set `bantime = 86400` and let it be.

## Critique of This Design

**Pros:**
1.  **Defense in Depth:** Fail2ban adds a layer on top of SSH hardening. Even if someone bypasses the firewall, they can't brute force the password (since it's disabled) or get banned after 3 tries.
2.  **Low Overhead:** Fail2ban parses logs asynchronously and only triggers actions when thresholds are met. It does not impact connection latency during normal operation.

**Cons:**
1.  **Complexity:** More moving parts mean more things to break. If `fail2ban.service` crashes, you lose protection until it restarts.
2.  **Latency on Ban:** The ban action involves parsing logs and executing iptables rules. In high-throughput environments (not home labs), this can introduce slight latency spikes during the ban event.
3.  **Dependency on Logs:** If you switch to `journalctl` for logging (`/var/log/auth.log` might be symlinked or moved in newer kernels), Fail2ban needs to know the new path.

**Alternative Consideration:**
For a home lab, I sometimes skip Fail2ban and use `iptables` rate limiting directly on the SSH port:
```bash
iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --set --name ssh
iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --update --seconds 600 --hitcount 3 --name ssh -j DROP
```
This is lighter on CPU than Fail2ban but harder to tune (e.g., handling different log formats). I stick with Fail2ban for its ease of configuration via `jail.local`.

## Final Verification

After applying changes, verify the service status and logs:

```bash
sudo systemctl status fail2ban
sudo tail -f /var/log/fail2ban.log
```

Simulate an attack from your own machine (if you have multiple interfaces) or use a different tool to test if `maxretry` triggers. You should see the IP banned in `/etc/iptables/rules.v4` (or equivalent).

**Remember:** This configuration assumes you have a stable way to reset SSH access if misconfiguration occurs. Always keep your console access options available before applying these changes.

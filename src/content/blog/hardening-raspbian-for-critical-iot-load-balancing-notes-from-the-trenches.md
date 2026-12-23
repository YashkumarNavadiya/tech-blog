---
title: 'Hardening Raspbian for Critical IoT Load Balancing: Notes from the Tre'
description: '# Hardening Raspbian for Critical IoT Load Balancing: Notes from the
  Trenches...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-raspbian-for-critical-iot-load-balancing-notes-from-the-trenches
---

# Hardening Raspbian for Critical IoT Load Balancing: Notes from the Trenches

We recently needed to spin up a small fleet of Raspberry Pi 4s (4GB RAM) to act as edge load balancers for our IoT sensor aggregation network. The architecture was simple conceptually: L2TP + HAProxy in front of a swarm of MQTT brokers and legacy microservices running on local gateways.

The reality of hitting the metal with Raspbian Bullseye revealed immediate bottlenecks and security gaps. Below is the hardening guide we settled on, including specific trade-offs we made (and regretted) to balance resource constraints with operational necessity.

## 1. Kernel Selection: The Pi Firmware Dilemma

Before installing OS, we debated between the Raspberry Pi Foundation's generic firmware and the `linux-image-raspi` from the Debian repo.
*   **Decision:** Stick with the standard `rpi-firmware` package provided by the OS installer or updated via `sudo rpi-eeprom-update -a`.
*   **Why:** Custom kernels introduce too many variables for a load balancer. Stability > squeezing out 5% more throughput here.
*   **Command:**
    ```bash
    sudo apt update && sudo apt install firmware-raspbian
    # Verify the current kernel version matches expectations before rebooting
    uname -r
    ```

## 2. Memory Management: `cgroups` and Swappiness Tuning

Raspbian defaults often enable swapping, which kills low-latency services. On a 4GB Pi running HAProxy, any swap activity spikes latency to unacceptable levels for telemetry data.

### Tradeoff Analysis
We disabled swap entirely. This means if memory hits physical limits (e.g., 3.2GB resident), the process OOMs immediately.
*   **Benefit:** Zero-latency spikes during GC or I/O wait.
*   **Risk:** No safety net for runaway background daemons (like `systemd-resolved` or logging buffers).
*   **Mitigation:** We monitor RSS closely; if we hit 95% utilization, the playbook is to restart non-critical services, not rely on swap.

### Implementation
Edit `/etc/dphys-swapfile` (or create a new overlay if you prefer manual control):
```bash
sudo nano /etc/dphys-swapfile
```
Ensure `CONF_SWAPSIZE=0` and `SWAP_FILE_SIZE=0`. Then regenerate the initramfs:
```bash
sudo dphys-swapfile swapoff
sudo dphys-swapfile confsize 0
sudo apt-get update && sudo apt-get install -f
```

Also, tune swappiness in `/proc/sys/vm/swappiness`:
```bash
# Set permanently
echo "vm.swappiness=1" | sudo tee /etc/sysctl.d/99-no-swap.conf
sudo sysctl -p
```

## 3. Network Stack Optimization

The default `sysctl` settings on Raspbian are too conservative for packet processing. We tightened TCP parameters to handle bursts from many IoT clients.

### Critical Sysctls
Create `/etc/sysctl.d/99-network-hardening.conf`:
```bash
# Increase file descriptor limits (important for HAProxy)
fs.file-max = 2097152

# Disable Nagle's algorithm to reduce latency on small packets (IoT telemetry often <1KB)
net.ipv4.tcp_nodelay = 1

# Adjust RTO for faster failure detection in unstable IoT networks
net.ipv4.tcp_retries2 = 4 
net.ipv4.tcp_slow_start_after_idle = 0

# Optimize TCP buffer sizes
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.core.netdev_max_backlog = 5000
net.ipv4.tcp_rmem = 4096 87380 67108864
net.ipv4.tcp_wmem = 4096 65536 67108864

# Enable TCP timestamps (optional, mostly for debugging)
net.ipv4.tcp_timestamps = 1
```
Apply immediately:
```bash
sudo sysctl -p /etc/sysctl.d/99-network-hardening.conf
```

**Critique:** Increasing `rmem_max` beyond physical RAM *can* cause OOM killer issues if the system gets stressed. We capped it at `16MB`, which is safe for our use case but would require tuning on 2GB Pis with heavy concurrent connections.

## 4. HAProxy Configuration & Resource Limits

We deployed HAProxy version 2.x (specifically 2.3 LTS). The config file (`/etc/haproxy/haproxy.cfg`) needs specific tweaks to prevent resource exhaustion.

### Key Config Snippets
```haproxy
global
    # Don't allow multiple threads; HAProxy is single-threaded but fast enough here.
    maxconn 4096
    
    # CPU affinity: Pin HAProxy to a specific core to reduce cache thrashing on quad-core Pis
    cpu-affinity sys 1 

defaults
    mode http
    timeout connect 5s
    timeout client 30s
    timeout server 30s
    option redispatch
    maxconn 2048

frontend ingress
    bind *:80
    option httplog format combined log syslog local0

listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
```

### File Descriptor Hardening
HAProxy on Raspbian often hits the default `ulimit` of 65535 too quickly under load. We raised this in `/etc/security/limits.conf`:
```bash
* soft nofile 65535
* hard nofile 65535
root soft nofile 65535
root hard nofile 65535
```

## 5. Security Hardening: The "Attack Surface" Audit

Standard Raspbian images include unnecessary services like `systemd-resolved`, `bluetooth`, and a full GNOME desktop suite (if installed via image). For an IoT LB, we stripped these down.

### Removal Steps
```bash
# Remove non-critical packages
sudo apt-get remove --purge gnome-desktop gnome-core blueman network-manager

# Disable Bluetooth service entirely to prevent accidental pairing or sniffing
sudo systemctl disable bluetooth.service bluetooth.socket
sudo systemctl stop bluetooth.service
sudo udevadm control --reload-rules && sudo udevadm trigger

# Remove systemd-resolved (use host file / etc/resolv.conf manually)
sudo apt-get purge resolvconf libnss-myhostname
echo "hosts 127.0.0.53" | tee -a /etc/nsswitch.conf # Ensure hosts still work via DNS if needed, or remove
```

### Fail2Ban Integration
We installed `fail2ban` to mitigate brute-force attempts on the HAProxy stats port (8404) and SSH.
```bash
sudo apt install fail2ban -y
sudo nano /etc/fail2ban/jail.local
```

**Config (`/etc/fail2ban/jail.local`):**
```ini
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 3
backend = systemd

[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 7200

[haproxy-statssh]
enabled = true
port = http,8404
filter = haproxy-statssh
logpath = /var/log/haproxy.log
maxretry = 2
findtime = 60
bantime = 86400 # 24 hours for stats port attacks
```

### SSH Hardening (Crucial)
Default RSA keys are legacy. ECDSA/ED25519 is mandatory.
```bash
# Generate new key without passphrase for automation scripts, or use ssh-agent
sudo mkdir -p /root/.ssh
sudo ssh-keygen -t ed25519 -f /root/.ssh/id_ed25519 -N ""
sudo install -o root -g root -m 0700 /etc/ssh/ssh_host_ed25519.pub \
    /root/.ssh/authorized_keys
```

## 6. Logging and Monitoring Reality Check

We do not use `rsyslogd` by default in production setups due to complexity. We switched to `journalctl` but realized the disk I/O on the Pi's SD card (or even NVMe via USB) becomes a bottleneck under heavy logging volume.

### The Disk Write Problem
Raspbian's root filesystem is often on the boot partition (`/boot`) and root on the main partition. Heavy logging fills `var/log` quickly.

**Solution:** We moved logs to an external SSD mounted at `/data/logs`.
```bash
# Mount external SSD
sudo mkfs.ext4 /dev/sda1
sudo mount /dev/sda1 /data
echo "/dev/sda1 /data ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab

# Update rsyslog or journald to use this path
sudo nano /etc/systemd/journald.conf
```

**Critical Setting:** Add `Storage=volatile` in `/etc/systemd/journald.conf` if the SSD is meant only for temp analysis, OR set `RateLimitIntervalSec=0` and `SystemMaxUse=` (e.g., 2G) to allow overwriting old logs automatically. However, **never** rely on `RateLimitBurst` for audit logs; use rotation (`logrotate`) instead.

### Log Rotation Strategy
```bash
sudo apt install logrotate -y
sudo nano /etc/logrotate.d/haproxy-journal
```

**Content:**
```conf
/var/log/journal/*.journal {
    size 10M
    rotate 20
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root system-journal
    # Critical: Ensure the destination partition has free space!
}
```

## Failure Modes and Lessons Learned

1.  **SD Card Degradation:** Even with `noatmp` mounts, the SD card in the boot slot will eventually die after 2-3 years of high-write logging.
    *   *Mitigation:* Always monitor SMART status on USB NVMe drives. If using a Pi for critical state, migrate to USB-C NVMe immediately. Do not trust the internal eMMC or SD card for production logs >1 month retention.

2.  **HAProxy Thread Affinity:** The `cpu-affinity` directive requires HAProxy 2.4+. On older 2.3 builds, you must manually pin processes via cgroups (`cgexec`) or rely on `sched_setaffinity`. We found that forcing HAProxy to a single core actually reduced contention on the quad-core Pi compared to spreading threads across all cores during burst loads.

3.  **Network Name Resolution:** Disabling `systemd-resolved` breaks some Docker container networking setups if they expect the default resolver.
    *   *Fix:* Ensure `/etc/resolv.conf` points to a reliable upstream (e.g., 192.0.2.1 or your edge router). Use a static hosts file for internal DNS if DHCP is unreliable.

4.  **The "It Works" Trap:** Running `sudo apt update && sudo apt upgrade` during high load can cause HAProxy to drop connections while the package manager holds locks.
    *   *Rule:* Never upgrade core networking packages (`iptables`, `bridge-utils`, `libcap2`) without a rolling restart plan. Schedule updates during maintenance windows.

## Final Thoughts

Hardening Raspbian for critical workloads isn't about making it "enterprise-grade"; it's about knowing exactly where the knife-edge is and standing close to it. By disabling swap, pinning cores, stripping network services, and moving logs off volatile media, we achieved a stable enough platform to handle thousands of IoT telemetry packets per second without dropping state.

The trade-off? Less flexibility in package management and a higher initial setup cost (time spent scripting). But for critical infrastructure on ARM64, that is the price of admission.
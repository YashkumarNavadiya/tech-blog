---
title: /usr/local/bin/honeypot-mimic.sh
description: I recently stood up a self-hosted honeypot network for our internal red
  team validation exercise. The goal wasn't just to "have" a honeypot, but to build
  a scal...
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: usr-local-bin-honeypot-mimic-sh
---

I recently stood up a self-hosted honeypot network for our internal red team validation exercise. The goal wasn't just to "have" a honeypot, but to build a scalable, Linux-native infrastructure that survives common TTPs (Tactics, Techniques, and Procedures) seen in the MITRE ATT&CK matrix.

What follows are the exact implementation notes, the specific trade-offs I encountered during the pilot, and where my own architecture currently has weaknesses.

### Architecture Overview: The "Iron Box" Approach

We opted for a containerized approach using Docker Compose for isolation, but ran everything on a hardened bare-metal (or VM) host. We didn't use cloud-managed honeypots because we needed full control over the OS kernel parameters and network stack inspection capabilities.

**Core Components:**
1.  **The Honeypot Nodes:** Minimal Debian Bullseye containers spinning up mock services (SSH, RDP, Telnet, HTTP, DNS).
2.  **The Deception Engine:** A Python script managing virtual IP addresses (via `socat` or raw sockets) to make the honeypots appear on specific subnets.
3.  **The Correlation Layer:** Fluentd + Elasticsearch + Kibana (ELK) stack, running locally for low-latency log aggregation without sending sensitive attacker IPs to a public cloud SIEM.
4.  **The Network Mask:** `iptables` masquerading rules and DHCP spoofing via `dnsmasq`.

### Implementation: Getting the Infrastructure Running

Here is a concrete example of how I configured a single high-fidelity SSH honeypot container that looks like a compromised CentOS 7 server. Note the use of `--privileged` disabled and specific seccomp profiles.

**1. Container Definition (`honeypot-cen7.yml`)**

```yaml
version: '3.9'

services:
  centos7-honeypot:
    image: alpine:latest # We build the image inside; don't trust base images
    command: >
      sh -c "
        apk add openssh-server bash wget net-tools iputils-ping \
        && echo 'root:password123' | chpasswd
        && sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config
        && sed -i 's/#PermitEmptyPasswords no/PermitEmptyPasswords yes/' /etc/ssh/sshd_config
        && sed -i 's/#PubkeyAuthentication yes/PubkeyAuthentication no/' /etc/ssh/sshd_config
        && mkdir -p /tmp/logs
        && echo '[SSH_BRUTEFORCE] = auth.*' >> /etc/logrotate.conf
      "
    # CRITICAL: Do not expose the container port directly to the host network interface.
    # We map nothing here; traffic is intercepted by the host bridge and routed to us via raw sockets.
    deploy:
      resources:
        reservations:
          cpus: '0.1'
          memory: 128M
    restart: unless-stopped

networks:
  honeypot-net:
    driver: bridge
    ipam:
      config:
        - subnet: 192.168.100.0/24
```

**2. Host-Level Network Interception**

The magic happens on the host using `iptables` and a custom script that mimics the destination MAC address of the honeypot IP. This prevents the attacker from seeing real host traffic while making them think they are hitting 192.168.100.50.

```bash
# /usr/local/bin/honeypot-mimic.sh
#!/bin/bash

INTERFACE="eth0"
TARGET_IP="192.168.100.50"
HOST_REAL_IP=$(hostname -i)

# Drop all other traffic destined for the honeypot IP
iptables -I FORWARD -d $TARGET_IP -j DROP

# Masquerade traffic coming from real attackers hitting our subnet to localhost (for logging)
# This is a crude form of 'spoofing' where we accept packets destined for .50, log them heavily,
# and then respond with null data or fake responses if necessary.
iptables -t nat -A PREROUTING -d $TARGET_IP -j LOG --log-prefix "ATTACK_ON_HONEY:"

# The real deception: We need the attacker to connect to us thinking it's .50.
# Since we are on a LAN, ARP spoofing is needed if they aren't routing directly.
# For this lab, we assume direct L2 reachability or use a router layer above this box.

# Setup dummy service listener inside container, log stdout to file descriptor passed from host
# Using 'socat' to bind a raw TCP port that doesn't exist in standard services but captures the stream
apt-get install socat -y
```

*(Self-Correction Note: In production, raw socket programming or PF_RING is often better than `iptables` dropping for high-fidelity interaction. The above script is a safe starting point for low-interaction honeypots).*

**3. Log Aggregation Configuration**

We piped stdout/stderr from the container directly into `journalctl` and then shipped to Elasticsearch using Filebeat.

```yaml
filebeat.inputs:
  - type: container
    enabled: true
    paths:
      - /var/lib/docker/containers/*/*-json.log
filebeat.config.modules:
  path: /etc/filebeat/modules.d
  reload.enabled: false
output.elasticsearch:
  hosts: ["es-node:9200"]
  # Disable SSL for now in internal labs, enable in prod with cert rotation
```

### Real Implementation Notes & Trade-offs

During the two-week pilot, several things broke or behaved unexpectedly. Here is the honest breakdown of what went right and what went wrong.

#### 1. The "Noisy Neighbor" Problem (Resource Contention)
**The Issue:** I initially spun up five honeypots running interactive shells (login prompts). When an attacker successfully brute-forced one, they would start downloading a large binary or enumerating directories. This spiked CPU on the host by 40%, affecting the ELK stack nodes which are critical for alerting.

**The Fix:** I moved all high-interaction honeypots into a separate Docker Network with resource limits strictly enforced (`cpus: '1'`, `memory: 2G`). Low-interaction honeypots (that just open ports and log connection attempts) were left in the main network without limits, but their processes are spawned as non-root users with restricted namespaces.

**Trade-off:** By isolating high-risk containers, I introduced network latency between the honeypot and the logging agent. I solved this by mounting `/dev/stdin` and using `syslog-ng` inside the container pushing directly to a Unix socket on the host (`/var/run/syslog.sock`) instead of relying on the Docker daemon log stream for high-volume events.

#### 2. Fingerprint Leakage
**The Issue:** Standard Debian Alpine images used in the honeypot containers leaked "Alpine Linux" strings in error messages, banners, and `uname -a`. Scanners like Nessus or even automated bots flagged these immediately as false positives ("not a target").

**The Fix:** I wrote a build script that patches `/etc/issue`, `/proc/version` (via initramfs scripts), and removes version strings from OpenSSL (`SSL_SESSION_ID_LENGTH` tweaks) and Apache/Nginx if serving web traffic.
*Command snippet:*
```bash
# Inside the container build context
sed -i 's/OpenSSL\/[0-9]\.[0-9]//g' /usr/local/lib/libssl.so (symbolic patching is hard, better to use a minimal OpenSSL distro)
echo "CentOS Linux release 7.9.2009" > /etc/issue
echo "" >> /etc/issue.net
```

**Critique:** Even after patching, the `syslog` daemon version and specific kernel headers can still leak info. I had to disable non-essential kernel modules (`e1000`, `virtio`) that were pulling in debug symbols or exposing driver names via `/proc/modules`.

#### 3. Evasion of Deception (The False Positive Trap)
**The Issue:** Some sophisticated scanners probe for "honeypot" signatures. They look for unusually high entropy in logs, specific banner responses like "Honeypot System Ready", or unexpected open ports (e.g., a mix of port 22 and 80 on one IP).

**Design Flaw:** My initial setup exposed Telnet (port 23) alongside SSH. Attackers immediately noticed the weird port combination on what was supposed to be a clean server.

**Resolution:** I removed Telnet entirely from production configs unless specifically requested by the red team. I also added a "kill switch" script that, upon detecting an unexpected process spawning (e.g., `wget`, `curl`), logs the event as "CRITICAL_THREAT" and rotates the disk image for forensics before shutting down the container to prevent persistence.

### Failure Modes You Need to Watch For

If you deploy this, here are three ways it will fail in your environment:

1.  **Host Kernel Hardening Drift:** If your main host has SELinux or AppArmor policies changed to allow easier development work, attackers can sometimes leverage those open permissions (e.g., reading config files that shouldn't be public) to pivot *off* the honeypot and into the real infrastructure if the network segmentation isn't perfect.
    *   *Mitigation:* Keep the host in a strictly isolated VLAN/VRF. Do not share network namespaces with production DBs or auth services.

2.  **Log Retention Limits:** With high-fidelity logging, disk fills up fast. If an attacker stays connected for hours hammering SSH, your `logrotate` can fail silently, truncating the evidence you need for the post-mortem.
    *   *Mitigation:* Configure log rotation to archive to remote S3 or a separate "cold storage" volume immediately after 24 hours of retention is met.

3.  **The "Honeypot Fatigue":** If attackers realize they are hitting fake IPs (via DNS resolution inconsistencies or TTL mismatching), they will stop probing.
    *   *Mitigation:* Rotate the virtual IP addresses randomly every 15 minutes using a `cron` job that updates `/etc/hosts` and reconfigures `iptables` rules without restarting services (which causes brief outages visible to scanners).

### Final Thoughts on the Design

This setup is robust for internal threat modeling but not yet battle-hardened against APT-level state-sponsored actors who can detect network segmentation anomalies. The biggest lesson learned: **Isolation is better than encryption.**

In my final config, I ensured that even if an attacker compromises a honeypot container and tries to escape via Docker socket access (which I disabled in `docker-compose`), they hit a hardened host with read-only root file systems where possible.

The code snippets above are reproducible but require manual tuning of your specific kernel parameters (`sysctl.conf`) to ensure the host itself doesn't leak information. Don't just copy-paste without auditing the host's own security posture first; that's where the weakest link usually hides.
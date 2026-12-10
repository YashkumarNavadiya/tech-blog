---
title: 'Securing the Home Lab Edge: Integrating OpenTelekom Cloud with On-Prem'
description: '# Securing the Home Lab Edge: Integrating OpenTelekom Cloud with On-Premise
  Infrastructure...'
pubDate: '2026-12-10'
tags:
- engineering
- tech-blog
author: Yash
slug: securing-the-home-lab-edge-integrating-opentelekom-cloud-with-on-premise-infrastructure
---

# Securing the Home Lab Edge: Integrating OpenTelekom Cloud with On-Premise Infrastructure

We recently consolidated a fragmented home lab setup (Raspberry Pi cluster running Proxmox, a standalone Ubuntu server for monitoring, and an old PC acting as a gateway) into a hybrid architecture using OpenTelekom Cloud (OTC). The goal was to offload stateful services (database tiers, heavy compute nodes) to the cloud while keeping latency-sensitive logic on-premise, secured by a strict perimeter.

The result isn't a "set and forget" firewall; it's a complex mesh requiring precise NAT handling, eBPF-based filtering, and careful key rotation strategies. Below are the implementation notes, configs, and where we actually broke things.

### Architecture Overview
*   **On-Premise**: Raspberry Pi 4 (Docker host for monitoring), Old PC (Linux Gateway).
*   **Cloud**: OTC Public Cloud (ECS instance for PostgreSQL, S3 for backups).
*   **Connectivity**: Managed via `tailscale` over OTC VPC peering + SSH tunneling for admin access.
*   **Secrets**: HashiCorp Vault deployed in OTC; KMS integration for key wrapping.

---

### 1. Network Topology and Security Groups (Security Groups)

The first mistake most people make is opening `0.0.0.0/0` to a security group expecting the cloud provider's internal logic will handle it. It doesn't. If you open port 22 or 5432 globally, your bastion host is compromised before the traffic hits the instance metadata service.

**The Strategy:**
*   **Ingress**: Only allow specific CIDRs from the home lab IP range (e.g., `192.168.100.0/24`) and the OTC VPC peering CIDR.
*   **Egress**: Restrict database ports to the on-premise gateway IP only.

**Implementation: OTC Security Group Config**

We defined a custom security group `sg-home-lab-db-tie` attached to the DB subnet:

```bash
# Note: These commands assume you are using the OpenTelekom Cloud CLI or API wrapper.
# If using the web console, ensure your rules match this logic exactly.

# Rule ID: SG-ALLOW-DB
Action: Allow
Protocol: TCP
Port: 5432 (PostgreSQL)
Source IP: <ON-PREMISE-GATEWAY-PUB-IP>/32
Description: "Allow DB access only from on-prem gateway"

# Rule ID: SG-DENY-WORLD
Action: Deny
Protocol: ALL
Port: ALL
Source IP: 0.0.0.0/0
Description: "Implicit deny all external traffic (handled by default, but explicit for audit)"
```

**Critical Failure Mode:**
We encountered an issue where the OTC metadata service (`169.254.169.254`) blocked outbound connections from our on-premise machine if we didn't explicitly allow `169.254.0.0/16` in the egress rules of our home firewall before trying to fetch OTC credentials. Always whitelist the metadata IP range in your local UFW/NFTables config first.

**Local Enforcement (NFTables on Gateway):**
```bash
# Flush existing rules for clarity
nft delete table inet home_lab_nat

# Create filter chain for incoming cloud traffic
nft add table inet home_lab_filter
nft add chain inet home_lab_filter input { type filter hook input priority 0 \; policy drop \; }

# Allow established connections
nft add rule inet home_lab_filter ct state established,related accept

# Allow specific OTC management IPs (Replace with your actual VPC peering range)
nft add rule inet home_lab_filter ip saddr 203.0.113.0/24 ct state new tcp dport 22836 accept
```

---

### 2. Encrypted Connectivity via Tailscale + OTC Peering

Using raw IPSEC or Wireguard directly on the OTC instance often hits egress restrictions unless you are on a specific enterprise plan. We found that deploying `tailscale` agents inside the OTC VMs is more resilient. It automatically handles the NAT traversal required to bridge the home lab network with the cloud VPC.

**Agent Deployment Script (Deployed via User Data):**
```bash
#!/bin/bash
# Install Tailscale on OTC ECS instance

curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --auth-key=$AUTH_KEY_FROM_ENV --accept-dns=false --states-dir=/var/lib/tailscale/
# Do NOT run as daemon; mount state files to local storage for persistence across restarts.
```

**The Tradeoff:**
We initially tried to use Tailscale DNS for name resolution directly inside the OTC container orchestration layer (Kubernetes/K3s). This introduced a 200ms+ latency spike on initial pod startup due to DNS re-resolving every time the node joined the mesh.
*   **Fix**: We pinned the `resolv.conf` of the OTC nodes to use the home lab's internal DNS server (`192.168.100.5`) instead of Tailscale's DNS proxy.
*   **Command**:
    ```bash
    echo "nameserver 192.168.100.5" > /etc/resolv.conf
    chmod 444 /etc/resolv.conf
    ```

**Failure Mode:** If the home lab router loses power, Tailscale nodes time out after ~30 seconds of no heartbeat. This triggers a "draining" state in Kubernetes where pods get killed with `CrashLoopBackOff` even though the application itself is fine. We added a watchdog cron job to force a restart of the container orchestrator if the Tailscale status file hasn't been updated in 45 seconds.

---

### 3. Secrets Management: Vault Integration

Running applications directly with environment variables loaded from `.env` files stored on the EC2 disk is a non-starter for anything beyond a hobby project. We integrated HashiCorp Vault running within the OTC VPC.

**Key Rotation Strategy:**
We do not rotate secrets centrally without a trigger. Instead, we use Vault's built-in auto-rotation logic for ephemeral tokens and manual rotation for root CA keys via the API.

**Reproduction Steps to Rotate DB Passwords:**
1.  Generate new password in Vault UI or CLI:
    ```bash
    vault secrets rotate -field=password /app/database/creds/postgres
    ```
2.  Propagate to application config maps. We use a ConfigMap watcher sidecar that detects volume changes:
    ```yaml
    # Sidecar deployment snippet
    spec:
      containers:
        - name: config-reloader
          image: jpetazzo/configmap-reloader:v0.3.0
          args:
            - --watch
            - --wait
            - --mount-path=/etc/app/config.d/
          volumeMounts:
            - name: app-config
              mountPath: /etc/app/config.d/
      volumes:
        - name: app-config
          configMap:
            name: db-secrets-configmap
    ```

**Critique of Design Choice:**
We decided against using the OTC-provided KMS for encryption-at-rest on the root volume because their documentation suggests it only encrypts specific EBS volumes, not ephemeral disk mounts used by Docker containers. We opted for `ecryptfs` on the user home directory and LUKS on the boot drive, generating keys via Vault PKI.

---

### 4. Monitoring and Alerting (Prometheus + OTC Metrics)

OTC provides basic metrics (CPU, Memory, Network) via CloudWatch-style dashboards, but they lack granularity for application-level errors. We shipped a custom Prometheus agent to the OTC ECS instances.

**Configuration: `prometheus.yml` snippet for remote_write:**
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'otc_instance_metadata'
    static_configs:
      - targets: ['localhost:9180'] # Assuming OTC agent exposes metrics locally

remote_write:
  - url: http://<HOME-LAB-PROMETHEUS>:9090/api/v1/write
    basic_auth:
      username: <vault-token>
      password: <hashed-secret> # Rotated daily via Vault
```

**Failure Mode:** High CPU spikes on the OTC instance caused by the `cloud-init` package scanning network interfaces every 60 seconds resulted in memory fragmentation. We disabled the automatic network scanning by modifying `/etc/cloud/cloud.cfg` to set `auto_upgrade: false` and removing the default cloud agent scripts, reducing baseline load by ~2% idle CPU.

---

### Summary of Tradeoffs and Honest Critiques

1.  **Complexity vs. Security**: Adding Tailscale and Vault solved our segmentation issues but increased MTTR (Mean Time to Repair) significantly. A junior engineer cannot spin up an instance without understanding the dependency on the home lab DNS and Tailscale authentication keys. We had to write a comprehensive "Kickstart" script for new instances that pulls all these configs automatically, but even then, human error remains a risk.
2.  **Latency Perception**: Users interacting with the home lab via the OTC interface perceive higher latency (approx. 40ms) due to the NAT traversal through Tailscale and the additional hop to the home router's firewall rules. This is acceptable for internal tools but unacceptable for public-facing APIs. We mitigated this by terminating TLS at the OTC load balancer and keeping the internal mesh plain-text over Tailscale (encrypted by the underlying IP protocol).
3.  **Vendor Lock-in**: While OpenTelekom Cloud offers good pricing, their API rate limits are strict compared to AWS or Azure. Our script for rotating secrets hit the limit during a scheduled rotation window. We now batch these operations and implement exponential backoff logic in our orchestration layer.

This setup works, but it requires active management. The "set and forget" assumption fails quickly once you introduce cross-prem encryption and stateful failover logic.
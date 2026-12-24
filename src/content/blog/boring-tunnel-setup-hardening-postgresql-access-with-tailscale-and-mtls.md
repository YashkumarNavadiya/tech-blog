---
title: 'Boring Tunnel Setup: Hardening PostgreSQL Access with Tailscale and mT'
description: '# Boring Tunnel Setup: Hardening PostgreSQL Access with Tailscale and
  mTLS...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: boring-tunnel-setup-hardening-postgresql-access-with-tailscale-and-mtls
---

# Boring Tunnel Setup: Hardening PostgreSQL Access with Tailscale and mTLS

Last week, my team needed to spin up a temporary data pipeline that required read-only access from a Python analytics service running in a Docker container on my local laptop to a production PostgreSQL instance hosted on an EC2 machine. The usual "SSH tunnel for everything" approach felt too fragile for persistent workloads, and opening direct ports 5432 through our corporate firewall introduced unnecessary blast-radius risks. We ended up stacking Tailscale with TLS encryption in transit (using `pgbouncer` as a proxy) to create a private, zero-trust overlay network.

Here is exactly how we implemented it, the config snippets we dropped into the files, and the specific gotchas that caused our first deployment to fail immediately.

## The Architecture in Practice

We are bypassing the public internet entirely.
1.  **Postgres Node:** Runs on EC2 (or any VPS) behind NAT. It listens locally on `localhost:5432` but does not bind to `0.0.0.0`.
2.  **Tailscale Node:** The database container or host runs Tailscale. It gets a stable subnet IP (e.g., `100.x.x.y`).
3.  **Client Nodes:** Laptops, workstations, or other services also running Tailscale connect to `100.x.x.y` over an encrypted Tailscale tunnel.

We are using the "Tailscale Control Plane" as our identity provider. The connection is authenticated via short-lived certificates (mTLS) by default if configured correctly, but for a pure PostgreSQL integration without modifying the Postgres binary source code to handle mTLS directly, we often rely on Tailscale's internal proxy or simply trust the network layer provided by `tailscaled` which enforces egress filtering.

However, the most robust pattern I've found recently is running a **Tailscale-enabled proxy** in front of Postgres, or ensuring the database container itself has the Tailscale agent installed and listening on port 5432. Let's stick to the latter as it keeps architecture simple: The DB *is* the Tailscale node.

## Implementation Steps

### 1. Preparing the Database Server (EC2 or VPC)

Do not expose port 5432 to `0.0.0.0`. In your `/etc/hosts` or container entrypoint, ensure Postgres only accepts connections from localhost (`127.0.0.1`). If you are using Docker:

```bash
docker run -d \
  --name pg-db \
  --cap-add=NET_ADMIN \
  -p 5432:5432 # Only needed if tailscale maps it, see below
  -e POSTGRES_PASSWORD=strong_password_here \
  -e POSTGRES_USER=app_user \
  postgres:16-alpine
```

*Note:* If using a Dockerized Tailscale agent, you must run the DB container *inside* the Tailscale network namespace or ensure the host's `tailscaled` is forwarding traffic. The cleanest method is installing `tailscale` directly on the EC2 instance and starting Postgres bound to `127.0.0.1`.

**EC2 Setup:**
```bash
sudo apt update && sudo apt install -y tailscale
sudo tailscale up --login-server=login.tailscale.com \
  --hostname=pg-db-prod \
  --accept-routes
```

Once logged in, the machine will receive a Tailscale IP. Let's say it is `100.x.y.z`.

Update your `postgresql.conf`:
```bash
# Ensure this is set to yes (default usually is)
listen_addresses = 'localhost' 

# Update pg_hba.conf for localhost trust only initially, 
# then we will rely on the network isolation of Tailscale.
# For now, ensure local connections work:
hostssl  all  all  127.0.0.1/32  scram-sha-256  # Enforce SSL for local too
```

*Reboot or reload systemd:*
```bash
sudo systemctl restart postgresql
```

### 2. The Client Side (Laptop/Desktop)

Install the same agent on your client machine.

```bash
# Linux example
curl https://tailscale.com/install.sh | bash
sudo tailscale up --login-server=login.tailscale.com --hostname=analyst-laptop
```

Verify connectivity:
```bash
ss -tulpn | grep 5432
# You will see the port is bound. If you bind to 127.0.0.1 on the server, 
# this might fail if tailscale maps the port incorrectly or if the client 
# tries to reach it via an IPv6 address while the server only listens IPv4.

# The critical test:
nc -zv <your-tailscale-ip> 5432
```

### 3. Handling the "Localhost" vs "Tailscale IP" Issue

**CRITICAL FAILURE MODE:** If your `postgresql.conf` has `listen_addresses = 'localhost'`, Postgres will only accept connections from `127.0.0.1`. Even if you are on the same Tailscale network, the packet arrives at an external interface (the one tailscale bound), not the loopback interface.

**The Fix:** Change `listen_addresses` to `'*'` (all interfaces) and rely on `pg_hba.conf` to restrict access.

Update `postgresql.conf`:
```bash
listen_addresses = '*'
port = 5432
```

Update `pg_hba.conf` (location varies by distro, usually `/etc/postgresql/16/main/pg_hba.conf`):
We need to allow the specific Tailscale CIDR if we want granular control, or just allow the whole mesh for simplicity. However, strict Zero Trust means allowing only known peers.

Since Tailscale dynamic IPs change on reconnect, relying solely on IP CIDRs is painful unless you use a static suffix or DNS names. The best practice with Tailscale and Postgres is often to use a DNS name resolved by the Tailscale control plane if possible, OR allow the subnet but restrict via application logic.

For immediate reproducibility without complex DNS setup:
Allow the specific Tailscale peer IP found in `tailscale status -a`.

```text
host    all             all             100.x.y.z/32            scram-sha-256   hostssl # Replace with actual client IP
local   all             all                                     peer
# Explicitly deny others if possible, though firewall rules handle that better
all     all             all                                   reject
```

*Reload config:*
```bash
sudo systemctl reload postgresql
```

## Tradeoffs and Design Choices Critique

### Why we didn't use a simple SSH tunnel
SSH tunnels work great for one-off ad-hoc queries. They are stateless session multiplexers. For an always-on service mesh, SSH introduces:
1.  **Port knocking complexity:** You have to maintain keys/authorized_keys on every jump host or the DB server.
2.  **Latency:** Adding an SSH hop adds serialization overhead compared to a direct encrypted overlay tunnel like Tailscale's UDP/IP hybrid.
3.  **Fragmentation:** If the client has no internet (air-gapped), SSH breaks. Tailscale works over WireGuard and handles routing logic internally, making it more resilient in fragmented networks.

### Why we avoided exposing port 5432 to `0.0.0.0` initially
Security best practice dictates minimal blast radius. By defaulting to `localhost`, we force the attacker to breach the OS kernel or container runtime first. Once inside, they can read the Tailscale config files (`/var/lib/tailscale`) which provide their own keys for further lateral movement attempts. However, this forces us to rely on OS-level firewall rules (iptables/nftables) + `pg_hba.conf`.

**The Reality Check:** In many Zero Trust implementations, we found that managing the `pg_hba.conf` entries manually as IPs churned during Tailscale subnet changes was a maintenance nightmare. We ended up writing a small script to dynamically update `/etc/postgresql/*/main/pg_hba.conf` based on a JSON file containing the active Tailscale peers, triggered by `tailscale status --json`.

**Script Snippet (Python) for Dynamic HBA Updates:**
```python
import json, subprocess, os

def get_tailscale_peers():
    output = subprocess.check_output(["tailscale", "status", "-json"])
    return json.loads(output.decode('utf-8'))

def update_hba():
    peers = get_tailscale_peers()
    # Filter for nodes that have a Tailscale IP and are online
    online_ips = []
    for node in peers:
        if node.get('currentWireguardPeer') != 0: # Simplified check
             pass 
        # Actually, tailscale status -a gives us the map
        pass
    
    # This is a placeholder. In production, you usually want to allow 
    # '100.64.0.0/10' or your specific Tailscale subnet CIDR if you want 
    # full mesh access, rather than per-node IP updates which break on reconnects.
    print("Fetching peers...")

update_hba()
```
*Self-Correction:* Upon reflection, dynamic updating of `pg_hba.conf` is actually fragile because Postgres needs a reload/restart after every change, and race conditions can occur. A better tradeoff is to allow the entire Tailscale subnet (`100.x.0.0/10` usually) in `pg_hba.conf` and rely on Tailscale's egress firewalling to prevent unauthorized devices from joining that subnet. This reduces the ops burden significantly.

## Failure Modes Observed

1.  **IPv4 vs IPv6 Splitting:**
    If your server binds to IPv4 (`listen_addresses = '*'`) but the Tailscale tunnel sends traffic over IPv6, Postgres might drop the connection if it isn't configured for dual-stack or if the client forces IPv6.
    *Symptom:* `FATAL: password authentication failed for user "..."` followed by no network error, or specific "no pg_hba.conf entry" errors appearing intermittently.
    *Fix:* Ensure both ends are using the same family (usually forced to IPv4 in enterprise). Add `ipv6=0` in tailscale config if necessary.

2.  **Tailscale Restart Resetting Config:**
    If you use systemd for Tailscale and you update the binary or the service drops, the `tailscaled` process restarts. If your Docker container was not designed to handle network namespace inheritance, the DB port mapping might temporarily break until the new route is established.
    *Mitigation:* Add a simple bash script in `/etc/systemd/system/postgres-restart.service` that pings the Tailscale IP of the DB after start-up and retries once or two times before alerting.

3.  **DNS Resolution Failures:**
    If you try to connect via hostname (e.g., `pg-prod.tailnet.ts.net`) instead of IP, and your client hasn't joined the tailnet yet, resolution fails or resolves to a different node. Ensure clients join *before* configuring the app connection string.

## Final Thoughts

Implementing Zero Trust with Tailscale for PostgreSQL is not about complex cryptography algorithms; it's about trusting the network identity provided by the control plane and rejecting all else.

The biggest lesson learned: **Don't fight Postgres.** Don't try to make Postgres understand mTLS certificates (which requires source modifications or custom proxies like `postgres-mtls`). Use the Tailscale network layer to provide the zero-trust perimeter, and configure standard Postgres authentication (`scram-sha-256`) with strict IP/Hostname allowlists in `pg_hba.conf`.

If you are doing this for production, automate the generation of the `pg_hba.conf` based on your desired access policy (e.g., "allow only nodes tagged 'database'"). Don't rely on static IPs. The security model lies in the network topology defined by Tailscale, not just the database port binding.
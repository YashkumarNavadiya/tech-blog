---
title: Implementing Zero-Trust Network Access (ZTNA) Between On-Prem and Home
description: '# Implementing Zero-Trust Network Access (ZTNA) Between On-Prem and
  Homelab Clients: Real Talk from the Trenches...'
pubDate: '2026-12-18'
tags:
- engineering
- tech-blog
author: Yash
slug: implementing-zero-trust-network-access-ztna-between-on-prem-and-homelab-clients-real-talk-from-the-trenches
---

# Implementing Zero-Trust Network Access (ZTNA) Between On-Prem and Homelab Clients: Real Talk from the Trenches

I spent six months wrestling with visibility into my homelab, which sits on a standard dynamic IP behind an ISP-provided modem, trying to access internal services running in an AWS VPC and a bare-metal on-prem VM cluster. The "open port" approach (port forwarding) is dead for sensitive data. NAT traversal tools like ngrok are noisy and insecure at scale. I need ZTNA.

Here is the implementation using **Cloudflare Zero Access (ZTNA)** (formerly Cloudflare Gateway Tunnels). Why this stack? It runs entirely on my homelab hardware as a client, requires no public-facing ports on the source side, and leverages Cloudflare's edge for authentication.

## The Architecture

1.  **Edge**: Cloudflare Zero Access (Managed via dashboard or free tier limits).
2.  **Source Side (Homelab/On-Prem)**:
    *   A Linux VM acting as a "Connector" (running the `cloudflared` agent).
    *   Local network resources (Docker containers, bare-metal apps) accessible only by IP/Hostname within the local subnet.
3.  **Destination Side**: The Cloudflare Edge network.
4.  **Client Devices**: My laptop and mobile phone accessing `subdomain.domain.com`.

## Prerequisites

*   A Cloudflare account (Free plan is sufficient for basic ZTNA, though Enterprise has advanced policies).
*   SSH access to the machine hosting `cloudflared` (the homelab gateway).
*   A domain name pointing to your on-prem server or directly to `localhost` if you are tunneling a specific container IP.

## Implementation Steps

### 1. Prepare the Tunnel Host

I spin up a small Ubuntu 22.04 VM dedicated solely to this role. This is my "jump box" for the ZTNA agent.

Ensure connectivity to the internet and DNS resolution works:
```bash
curl ifconfig.co
ping -c 3 google.com
nslookup <your-domain-name>
```
*Critical Note*: If you are behind a strict corporate firewall or a non-routable IP environment (some homelabs), you might need to explicitly define the local routes so `cloudflared` knows how to reach your internal services.

### 2. Deploy the Tunnel Agent (`cloudflared`)

I opted for the systemd service method rather than manual execution for reliability. It handles restarts automatically if I accidentally reboot the host while working on something else.

Create `/etc/cloudflared/config.yaml`:
```yaml
tunnel: YOUR_TUNNEL_ID_FROM_DASHBOARD
credentials-file: /run/cloudflared/creds.json
ingress:
  - hostname: subdomain.domain.com
    service: http://127.0.0.1:8080
  - service: http://localhost:80
```

Generate the credentials (if missing):
```bash
# Replace with your tunnel ID from the Cloudflare dashboard
cloudflared configure --tunnel-id YOUR_TUNNEL_ID
```

Start the service:
```bash
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
```

**Verification**: Check if the tunnel is established and has public IP:
```bash
sudo journalctl -u cloudflared -f --no-pager | grep "Tunnel connection status"
# Output should show "healthy"
```

### 3. Configuring Local Routing (The Trickiest Part)

By default, `cloudflared` only knows about its own interface. If you want to expose a Docker container on port `8080`, the ingress service directive in the config above works if the container is bound to the host (`host:8080`) or if you forward the port on the tunnel host.

However, true ZTNA often involves exposing internal subnets. Let's say I have a PostgreSQL DB running at `10.0.0.5` that shouldn't be accessible from the public internet directly, but should be reachable via the tunnel.

I create a proxy inside the tunnel host to handle the routing. On the tunnel host:
```bash
docker run -d --name ztna-proxy \
  --cap-add=NET_ADMIN \
  --add-host=docker.host.internal:host-gateway \
  -p 8080:8080 \
  traefik \
  --providers.docker \
  --accesslog true \
  --api.address=:8080
```
Then update the Cloudflare config ingress to point to `http://localhost:8080` where Traefik acts as the reverse proxy.

**Tradeoff**: This introduces an extra hop (Cloudflare -> Tunnel Host -> Proxy -> App). Latency adds up, but it gives us granular control over which local IPs are exposed.

### 4. Setting Up Authentication

This is where most home lab setups fail or get lazy. I am rejecting any connection that doesn't present valid credentials immediately upon hitting the Cloudflare Edge.

Go to the Cloudflare Zero Access dashboard -> `Settings` -> `Access`.
1.  Enable **Single Sign-On (SSO)** or **Simple Password**.
2.  For homelabs, I often use a simple JSON Web Key Set (JWKS) generated locally using my own domain or a Google Workspace account for simplicity.

*Self-Correction during implementation*: Initially, I tried using a basic HTML form login hosted on the tunnel host itself. It was messy. Cloudflare's built-in "Simple Password" integration is robust enough. If you need OIDC (Okta/Keycloak), configure that in the dashboard instead of managing tokens yourself.

### 5. Testing Connectivity from External Clients

From my laptop outside the home network:
1.  Visit `subdomain.domain.com`.
2.  Click "Login".
3.  Authenticate via Google/Email/SAML.
4.  If successful, I should see the dashboard or app.

**Failure Mode Check**:
*   **Symptom**: "ERR_NAME_NOT_RESOLVED" or immediate redirect to a generic Cloudflare page even after login.
*   **Cause**: DNS TTL is too high, or `cloudflared` hasn't synced the hostname change.
*   **Fix**: Wait for TTL expiry (often 1 hour) or manually clear the Cloudflare DNS cache (`cloudflared flush-dns`). Restarting the tunnel often forces a re-registration of the hostname.

## Honest Critiques and Tradeoffs

### The "Connector" Single Point of Failure
Running `cloudflared` on a specific VM means that if that VM dies, *all* access stops. In my setup, I am using this small Ubuntu VM as a router/gateway for other services too. This is high risk.
*   **Mitigation**: Dockerize `cloudflared` and ensure the container runs in a separate network namespace if possible, or simply have an autoscaling group (not feasible for cheap homelab usually). The reality: I accept this single point of failure because provisioning a secondary VM for redundancy in a homelab is often overkill compared to just rebuilding the one broken instance.

### Latency and Extra Hops
Every request goes: `Client -> Cloudflare Edge -> Tunnel Host (Port 443) -> Local Proxy -> Local App`.
If my app takes 50ms to respond, adding the tunnel overhead adds another 10-20ms round trip depending on geolocation. For a dashboard or API, this is negligible. For real-time media streaming over ZTNA, it's painful. Do not try to stream video via standard HTTP tunnels unless you use specialized QUIC optimizations (which Cloudflare handles partially but compression adds CPU load).

### Port 443 Exhaustion on the Tunnel Host
Since `cloudflared` terminates TLS at the edge, it forwards decrypted traffic locally. If I am exposing multiple services (Web server, SSH, API), they all sit behind this tunnel host.
*   **Risk**: If I forget to configure rate limiting or WAF rules, my homelab becomes a pivot point for attacks. Cloudflare filters most of this, but I must ensure the *local* backend services are hardened.
*   **Action**: Disable SSH on the tunnel host interface if not strictly necessary, or restrict SSH access via Cloudflare's Zero Trust Access Control List (ACL).

### DNS Propagation Delays
When updating the ingress rule in the dashboard to point to a new local hostname or IP change:
*   **Reality**: It does not update instantly for all users. Cloudflare caches the tunnel connection status and hostnames at the edge.
*   **Workaround**: Use `curl` with `--resolve` flag during initial testing to bypass DNS caching locally, but remember real users will hit the cache until TTL expires. This is a known annoyance when migrating services within the homelab.

## Final Thoughts

Implementing ZTNA between on-prem and homelab clients via Cloudflare Zero Access removes the need for public IP ports entirely. It forces authentication before any payload reaches your network.

The implementation requires:
1.  A dedicated VM or container running `cloudflared`.
2.  Proper ingress configuration mapping local hostnames to local IPs/Ports.
3.  An identity provider (SAML/OIDC) or simple password policy defined in the dashboard.
4.  Patience waiting for DNS propagation when making changes.

If you are a hobbyist, the free tier is generous enough for personal use. If you are scaling this to an organization, ensure your compliance team reviews the data residency implications of routing traffic through Cloudflare's edge before deploying.

Stay vigilant, check logs (`journalctl -u cloudflared`), and don't trust the "open" nature of your homelab anymore.
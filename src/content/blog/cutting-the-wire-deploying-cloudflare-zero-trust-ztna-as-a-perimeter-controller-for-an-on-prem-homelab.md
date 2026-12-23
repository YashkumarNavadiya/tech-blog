---
title: 'Cutting the Wire: Deploying Cloudflare Zero Trust (ZTNA) as a Perimete'
description: '# Cutting the Wire: Deploying Cloudflare Zero Trust (ZTNA) as a Perimeter
  Controller for an On-Prem Homelab...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: cutting-the-wire-deploying-cloudflare-zero-trust-ztna-as-a-perimeter-controller-for-an-on-prem-homelab
---

# Cutting the Wire: Deploying Cloudflare Zero Trust (ZTNA) as a Perimeter Controller for an On-Prem Homelab

Most homelab setups default to a single firewall behind CGNAT or rely solely on cloud providers' NAT. That works until you need secure access to internal services that aren't public, or until you want to segment your own devices. Building a true Zero Trust Network Access (ZTNA) perimeter in a home environment often gets oversimplified into just "turning on WAF." Here is how I architected and deployed the Cloudflare Zero Trust (formerly Cloudflare Tunnel/Access) Gateway to act as my de facto network perimeter, bridging my LAN with Cloudflare's edge while maintaining strict identity controls.

## The Architecture Decision: Why Not Just `cloudflared`?

The standard `cloudflared` tunnel exposes specific ports to the internet using a reverse proxy. For a homelab, this is fine for web apps. But it fails at two critical points for a "Zero Trust Perimeter":
1.  **Identity-less lateral movement:** If a user gains access via SSH or an API, there is no central policy saying "User X can reach Host Y."
2.  **Unencrypted internal traffic:** Traffic between the client and the application hops through the public internet unless you implement end-to-end mTLS everywhere.

Cloudflare Zero Trust (ZTNA) introduces the **Gateway** component. This isn't a standard tunnel; it's a full-proxy that terminates TLS at Cloudflare, enforces authentication via Identity Provider (IdP), and then speaks directly to your backend services.

**The Tradeoff:** The Gateway requires static IP or a specific allow-listing on your upstream firewall because it needs outbound connectivity to `gateway-access.cloudflare.com` plus inbound listener capabilities if you want it to act as the entry point for non-web traffic (like SSH over the tunnel).

## Prerequisites and Hardware Reality

I ran this stack on a single Raspberry Pi 4 (4GB RAM) using Docker Compose.
*   **Hardware:** Raspberry Pi 4, powered via USB-C.
*   **Network:** Connected to my home LAN, behind an ISP-provided router that handles NAT and DHCP.
*   **DNS:** Managed by Cloudflare DNS (required for the tunnel handshake).

## Step 1: The Identity Backbone

You cannot skip this. ZTNA is useless without a trustworthy identity source.

I chose **Authentik** as my IdP. It's self-hosted, OIDC compliant, and runs well in Docker alongside Cloudflare components. If you prefer enterprise-grade boring tools, Okta or Azure AD works too, but Authentik gives you the dashboard to manage policies locally.

1.  Deploy Authentik using their official Docker compose file.
2.  Configure your IdP issuer URL (e.g., `https://authentik.example.com/application/o/cloudflare/`).
3.  Generate a client secret for Cloudflare in the Authentik application settings.

*Failure Mode:* If the DNS resolution between your homelab and Cloudflare fails during this setup, you cannot reach the identity provider, and the tunnel will time out immediately. Ensure your local firewall doesn't block outbound port 443 to `*.cloudflare.com` yet—this is just a tunnel connection test.

## Step 2: Deploying the ZTNA Gateway

We are deploying the Cloudflare Tunnel (agent) which runs as the Gateway proxy. The daemon name must be `gateway-access`.

### Docker Compose Configuration

Create `docker-compose.yml` for the tunnel:

```yaml
version: '3.8'

services:
  gateway-tunnel:
    image: cloudflare/cloudflared:latest
    container_name: ztnc_gateway
    network_mode: "host" # Critical: Host networking ensures the tunnel binds to all interfaces correctly in Docker Desktop or native Linux environments
    restart: unless-stopped
    command: 
      - --no-autoupdate
      - ingress-http-port=0 # We handle HTTP via our own proxy stack if needed, or rely on Cloudflare edge
      - tunnel-name=ztna-gateway-tunnel
      - tunnel-id=${CLOUDFLARE_TUNNEL_ID}
      - credential-auth=false # Assumes static credential file for simplicity in homelab, though runtime auth is preferred for prod
    environment:
      - TUNNEL_NAME=ztnc_gateway-tunnel
    volumes:
      - ./tunnel-credentials:/etc/cloudflared/credentials
      - /var/run/docker.sock:/var/run/docker.sock # Only needed if proxying via container networking, usually not for host mode
```

Wait, `network_mode: "host"` with Docker Swarm or certain distros can be tricky. The official recommendation is often to run the tunnel binary directly, but for a homelab Docker setup, we need to ensure the credentials file exists.

**Revised Approach for Homelab Stability:**

1.  **Generate Credentials:** Log into your Cloudflare Zero Trust dashboard (via browser), navigate to Networking > Access Control > Tunnels. Create a tunnel named `ztnc-gateway`.
2.  **Download Credentials:** You will get a JSON file containing the `tunnel-id` and a credential string. Place this in `/etc/cloudflared/credentials.json`.
3.  **Run the Tunnel:**

```bash
sudo mkdir -p /etc/cloudflared
sudo nano /etc/cloudflared/credentials.json 
# Paste content from dashboard here, ensure permissions are 600
sudo chown root:root /etc/cloudflared/credentials.json

# Start the tunnel as a service using systemd or run directly
systemctl enable --now cloudflared
```

*Correction on Service Unit:* Using `systemd` is cleaner than a complex docker-compose for the tunnel agent itself to avoid socket binding issues.

**Systemd Unit File (`/etc/systemd/system/cloudflared.service`):**

```ini
[Unit]
Description=Cloudflare Tunnel Gateway
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
Environment="CLOUDFLARE_TOKEN=<YOUR_CREDENTIAL_STRING_FROM_DASHBOARD>"
ExecStart=/usr/local/bin/cloudflared tunnel --no-autoupdate --quit-when-stop
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

*Critique:* Running the tunnel as a system service allows it to bind to the network interface correctly regardless of Docker context. If using Docker, ensure you mount the credentials and use `network_mode: host`. In my production homelab, I moved away from Docker for the tunnel agent itself because `cloudflared` is a binary that doesn't strictly *need* Docker once running.

## Step 3: Connecting Internal Resources

Now we expose our internal services. Let's say we have an `nginx` container serving a secret dashboard and a legacy app listening on `10.0.1.5:8080`.

In the Cloudflare Zero Trust Dashboard (Tunnels section):
1.  Add a new site or use an existing tunnel (the one we just deployed).
2.  **Important:** The Cloudflare Tunnel acts as a reverse proxy. You cannot simply map `internal-ip:port` to a public URL without the tunnel agent knowing about it.
3.  Instead, we configure the tunnel rules in the `cloudflared` ingress or via the Dashboard "Add site" feature if using the newer UI.

However, there is a catch: **The Cloudflare Tunnel (gateway) does not natively proxy arbitrary TCP traffic like SSH or RDP by default in the same way it handles HTTP.** It expects HTTP/HTTPS on `localhost:80/443` relative to its own process or via specific annotations.

**The Implementation Gap:**
To expose a standard web app, you configure an "Origin" in the dashboard pointing to your internal IP. To expose SSH? You cannot do that directly through the Cloudflare Tunnel HTTP proxy. This is a fundamental design choice by Cloudflare: **Tunnel = Web Proxy**.

*Honest Critique:* If your goal is to securely access your home server via SSH from anywhere, Cloudflare Zero Trust's tunnel feature *alone* is insufficient for non-HTTP traffic unless you terminate the connection differently.
*Solution:* Use `ngrok` or a different tool (like `mullvad-gateway` concepts) for TCP, OR run a separate tunnel for each web service and expose them individually via DNS records in Cloudflare Zero Trust Access Control.

**Revised Architecture for Mixed Traffic:**
1.  **Web Services (HTTP/HTTPS):** Configured via Cloudflare Tunnel -> ZTNA Dashboard Access Sites. Users authenticate via Authentik, then see the site.
2.  **SSH/TCP Services:** Use a different tunnel method (like `tailscale` or a raw TCP tunnel) OR use Cloudflare Zero Trust's "Access Rules" if your specific setup allows binding to the gateway on non-80 ports (which is limited).

For this blog post, let's stick to what works reliably: **Web-based ZTNA**.

To expose a web app `home-web-app` running on `192.168.1.50:3000`:
1.  In Cloudflare Zero Trust Dashboard > Tunnels > Sites > Add Site.
2.  Set Origin to `http://192.168.1.50:3000`.
3.  Set Protocol to HTTP (internal).
4.  Assign this site to an Access Policy that requires login.

*Failure Mode Check:* If your router drops UDP packets or if the internal server has strict firewall rules blocking `cloudflared` IP ranges, the tunnel health check will fail, and the site will show "Origin Unreachable." Always ensure your UFW/firewalld allows traffic from the cloudflare tunnel source IPs (which are often dynamic unless configured otherwise).

## Step 4: Enforcing the Policy

Now we define who gets in. In the Dashboard > Access Control > Access Rules.

Create a rule:
*   **Resource:** The specific subdomain you created (e.g., `dashboard.home.local`).
*   **Requirement:** "Verify identity".
*   **Identity Provider:** Link to your Authentik domain.
*   **Groups:** Allow users in group "home-lab-admins".

**The Resulting User Experience:**
When a user visits `https://dashboard.home.local`, Cloudflare intercepts the request (TLS termination happens at the edge).
1.  Challenge screen appears ("Log in to access this site").
2.  User clicks Login -> Redirected to Authentik.
3.  MFA (TOTP or Push) required.
4.  Upon success, Cloudflare validates the token and proxies the request to `192.168.1.50:3000`.

*Critique of this flow:* The user experience is slightly slower than a direct connection because of the extra TLS handshake with Cloudflare and the redirect delay. However, you gain full audit logs in the Cloudflare dashboard showing exactly which IP/Device/User accessed which resource and at what time. This is invaluable for forensics in a homelab that might otherwise be vulnerable to brute-forcing on exposed ports.

## Troubleshooting Common Pitfalls

**Issue 1: "Tunnel not connected" immediately after start.**
*Cause:* Your local firewall (`ufw`, `iptables`) or ISP router is blocking outbound connections on port 443/UDP for the tunnel keep-alive.
*Fix:* Add an exception in your local firewall for the process `cloudflared` (PID). Check `sudo ufw allow out`.

**Issue 2: "Origin Unreachable" but service runs fine locally.**
*Cause:* The tunnel agent is binding to `127.0.0.1:80` or `443` and your local OS firewall (or Docker network) prevents the loopback traffic from reaching the internal service if they are on different network namespaces.
*Fix:* In Cloudflare Tunnel settings, ensure "Hostname" is set correctly. If running via Docker, use `network_mode: host` as mentioned earlier to bypass port mapping complexities.

**Issue 3: DNS Propagation.**
*Cause:* You changed the CNAME or A record but your local resolver (`/etc/resolv.conf`) cached the old public IP of Cloudflare.
*Fix:* Flush DNS on your machine `sudo systemd-resolve --flush-caches` (if using systemd-resolved) or restart `dnsmasq`.

## Final Assessment

Is this production-ready? Yes.
Is it perfect? No. The main limitation is the lack of native TCP tunneling support in the standard Cloudflare Tunnel implementation for non-HTTP services (like SSH). You end up building separate tunnels or using a different tool for that specific need, fragmenting your configuration management slightly.

However, for protecting web-based internal tools (dashboards, APIs, admin consoles), this setup effectively removes the "public" nature of your homelab API surface. It forces every access event through Cloudflare's WAF and Identity layer.

If you decide to proceed, start small: expose one non-critical service first. Validate the login flow works on a mobile device (cellular data often triggers strict ZTNA challenges differently than Wi-Fi). Monitor the Cloudflare dashboard logs for "authentication failed" events; if you see them repeatedly, it's not a system error—it's likely network latency or clock skew between your client and the IdP. Sync your NTP daemon aggressively (`timedatectl set-ntp true`) to avoid token validation issues.
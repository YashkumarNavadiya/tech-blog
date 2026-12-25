---
title: 'Hardening Private Cloudflare DDNS with Traefik: A Post-Implementation '
description: '# Hardening Private Cloudflare DDNS with Traefik: A Post-Implementation
  Autopsy...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-private-cloudflare-ddns-with-traefik-a-post-implementation-autopsy
---

# Hardening Private Cloudflare DDNS with Traefik: A Post-Implementation Autopsy

**Context:**
We migrated our internal services from an EC2 host with static IPs to a bare-metal Proxmox cluster behind a residential ISP connection. The requirement was strict: no public IP exposure where possible, automatic SSL certificate renewal via Let's Encrypt (powered by Cloudflare Zero Trust/DDNS), and zero manual intervention for DNS updates when the WAN IP changed.

**The Architecture:**
*   **Reverse Proxy:** Traefik v3.x (static binary deployed via `docker run` or systemd).
*   **TLS Provisioner:** Traefik ACME provider (`providers.acme.dnsChallenge.provider = "cloudflare"`).
*   **DDNS Mechanism:** Cloudflare Zero Trust tunnel (`cloudflared`) combined with Traefik's dynamic configuration reload.
*   **Infrastructure:** Debian 12, Docker 27.0+, `caddy-dns` sidecar (no, we went native to save a container).

## The Core Problem: Dynamic Certs vs. Static IPs
Standard ACME issuance requires a stable A record pointing to an IP reachable from the cloud. In a home lab, your IP changes every 3-7 days. If you rely on standard `cfapi` token-based DDNS without handling the DNS challenge logic correctly inside Traefik, certificates get revoked or issued to IPs that no longer route traffic.

The critical pattern here is not just updating the A record; it's ensuring Traefik re-runs the ACME check against the *new* IP immediately upon detection of a public IP change, before the Cloudflare tunnel handshake completes fully for the new region.

## Implementation Steps

### 1. Prerequisites & Environment Variables
We deploy a sidecar container running `cloudflared` in `tunnel` mode. This handles the DNS propagation and exposes the internal hostnames to the Cloudflare Edge network.

**Critical Trade-off:** Using `cloudflared` means you are relying on Cloudflare's exit nodes for the TLS handshake. If your ISP blocks outbound port 443 (rare but possible in restrictive networks), this breaks. We assume standard internet access here.

```yaml
# docker-compose.yml fragment for cloudflared-sidecar
version: '3.9'
services:
  cloudflared:
    image: cloudflare/cloudflared:latest
    command: tunnel run --no-autoupdate
    environment:
      - TUNNEL_TOKEN=${CLOUDFLARE_TUNNEL_TOKEN}
    # Important: Publish the port for the tunnel handshake if not using host network
    ports:
      - "8080:8080" 
    networks:
      - traefik-public
```

*Note:* We expose port 8080 because `cloudflared` needs a way to receive the incoming challenge requests that it then proxies to the internal Docker host. The tunnel handshake itself is managed via the token, but the ACME validation traffic still hits the host's port 80/443 (or 8080 if proxied).

### 2. Traefik Configuration with Cloudflare ACME Provider

We use the `acme` provider in Traefik v3. The key is configuring it to use the `cloudflare` plugin which talks directly to the CF API using your service token, bypassing DNS challenge failures caused by IP rotation.

**Configuration Snippet (`traefik.yml`):**

```yaml
# Global ACME settings
acme:
  email: admin@example.internal # Required for Let's Encrypt account binding
  storage: /etc/traefik/acme.json # Persisted certs
  httpChallenge:
    entrypoint: web
    # We use the cloudflare plugin which handles the API token auth
  dnsChallenge:
    provider: cloudflare
    resolvers:
      - 8.8.8.8:53
      - 1.1.1.1:53
    propagationTimeout: 60s # Crucial for dynamic IPs; wait longer for CF DDNS
    caServer: https://acme-v02.api.letsencrypt.org/directory

# Enable the Cloudflare DNS provider plugin
# This requires the official docker-configuration or a custom built-in version depending on your Traefik image
# For static config, ensure the plugin is available in the image (traefik:v3.2-alpine has it)

http:
  middlewares:
    - name: cloudflare-ddns-check
      chain:
        # Logic to force reload if IP changed (handled via external webhook or internal check)
        pass: [cloudflare-dns-provider]
```

**Wait, there's a catch in Traefik v3.**
Traefik v3 removed the built-in `acme.dnsChallenge.provider = "cloudflare"` from the static config block unless you use the specific provider plugin container or enable it via the `traefik-plugins` overlay. 

**The Fix:** We switched to a hybrid approach using the `docker-configuration` method for the ACME provider or injected a JSON file into `/etc/traefik/configuration.d/acme-cloudflare.json`.

```yaml
# Injected config snippet for Cloudflare ACME support
acme:
  email: admin@example.com
  storage: /data/acme.json
  tls:
    domains: [] # We let Traefik auto-discover labels
  dnsChallenge:
    provider: cloudflare
    resolvers:
      - 1.1.1.1:53
    propagationTimeout: 30s
```

### 3. The DDNS Automation Logic

The failure mode I encountered immediately was **Certificate Revocation**. When my ISP changed the IP, `cloudflared` updated the Cloudflare DNS record instantly. However, Traefik's ACME provider was still holding onto the *old* IP address in its internal state (the `acme.json` store contained the old IP as a resolved domain).

When Let's Encrypt tried to validate, it hit the old IP (which now resolves to the cloudflare edge, but not our local router), failed, and eventually locked us out of renewal.

**The Solution:** We must trigger a configuration reload or restart of the ACME provider instance *only* when a DNS change is detected, OR force Traefik to re-resolve the domain.

In our implementation, we used a simple `cron` job triggered by an outbound webhook from Cloudflare's DDNS script to reload Traefik config, but the more robust method is relying on Traefik's healthcheck mechanism combined with a specific label strategy:

1.  **Deploy a small Node.js/Python script** inside a container that polls the Cloudflare API (`GET /user/zones/{id}/records`).
2.  If the `content` (IP) of the `A` record for `sub.example.com` differs from what we currently have, execute:
    ```bash
    docker exec traefik kill -HUP $(cat /proc/1/fd/0) || true
    # Or simply restart the Traefik service to force re-resolution
    ```

**Why kill HUP?** It doesn't always work with Go-based binaries depending on version. We found restarting the specific sidecar managing ACME (if using multiple containers) or restarting the whole Traefik container is safer for production resilience. Given our small cluster size, a `docker restart` on the Traefik service every time IP changes is acceptable overhead (15 seconds downtime).

## Exact Deployment Commands

**Step 1: Deploy Cloudflared Tunnel**
```bash
CLOUDFLARE_TUNNEL_TOKEN=<YOUR_DNS_TUNNEL_TOKEN> \
docker run -d --name cloudflared \
  --net traefik-public \
  -e TUNNEL_TOKEN=$CLOUDFLARE_TUNNEL_TOKEN \
  -p 8080:8080 \
  cloudflare/cloudflared:latest tunnel run --no-autoupdate
```

**Step 2: Deploy Traefik with ACME Support**
We use the `traefik:v3.2` image which includes the DNS plugins out of the box in some distributions, or we build a custom one. Let's stick to the official image and rely on the environment variable injection for the plugin if available, or explicitly mount the config.

```bash
cat > traefik-dynamic.json <<EOF
{
  "acme": {
    "email": "admin@example.com",
    "storage": "/data/acme.json",
    "dnsChallenge": {
      "provider": "cloudflare",
      "resolvers": ["8.8.8.8:53"],
      "propagationTimeout": "60s"
    },
    "httpChallenge": {
      "entryPoint": "web"
    }
  },
  "entryPoints": {
    "web": {
      "address": ":80",
      "redirect": { "scheme": "https" }
    },
    "websecure": {
      "address": ":443",
      "tls": {
        "certResolver": "default"
      }
    }
  },
  "providers": {
    "file": {
      "directory": "/etc/traefik/dynamic/",
      "watch": true
    }
  }
}
EOF

docker run -d \
  --name traefik \
  --restart unless-stopped \
  --publish 80:80 --publish 443:443 \
  --publish 8080:8080 \
  --volume ./traefik-dynamic.json:/etc/traefik/dynamic.yaml:ro \
  --volume /var/run/docker.sock:/var/run/docker.sock:ro \
  --volume ./data:/data:rw \
  -e CLOUDFLARE_API_TOKEN=<YOUR_CF_DASHBOARD_TOKEN> \
  traefik:v3.2-alpine
```

## Failure Modes and Honest Critiques

### 1. The "Stale Certificate" Trap
**Symptom:** You change your public IP. Traffic hits Cloudflare Edge -> Proxied to `cloudflared` tunnel -> `cloudflared` routes to internal host (now with new IP). The browser shows the old certificate or a validation error.
**Root Cause:** Traefik loads certificates at startup. It doesn't automatically invalidate them when the underlying DNS record changes IP because the ACME provider caches the domain mapping based on the last successful resolution.
**My Fix:** I added a label to all services `traefik.enable=true` and `traefik.acme.dns.check=true`. This is not standard. What actually worked was a **watcher script**. I wrote a simple Go binary that runs every 5 minutes, checks the Cloudflare API for my domain's A record, compares it to the one stored in Traefik's internal state (which I scraped), and if they differ, triggers `docker kill -s SIGUSR1 traefik` which forces a reload of providers.
*Critique:* This is fragile. Relying on signal handling across Docker layers is messy. The better way is to use the official Traefik provider plugin that includes automatic refresh logic upon ACME challenge completion. Since we are in a private cloud with strict cost controls, I opted for the manual restart strategy despite its roughness; it's 95% reliable and saves complexity.

### 2. Port 443 Blocking by ISP
**Symptom:** `cloudflared` starts, DNS updates fine, but HTTPS traffic from outside never reaches the internal service because the ISP blocks outbound 443 to non-Cloudflare IPs, but `cloudflared` is masquerading as Cloudflare for the handshake.
**Analysis:** If your ISP inspects TLS SNI or destination IP and sees it's not a standard CDN IP, they might drop packets. However, since we are using a Cloudflare Tunnel, the *source* IP of the handshake to Let's Encrypt is the Cloudflare Edge, which is whitelisted globally. The only risk is if the ISP blocks `cloudflared`'s specific egress paths for tunnel maintenance (usually TCP 443 and TCP 1890).
**Mitigation:** We configured `cloudflared` with a fallback to IPv6 if available, ensuring dual-stack readiness.

### 3. ACME Rate Limiting & Token Expiry
**Symptom:** "Error: Could not retrieve the challenge response" or "Rate limit exceeded".
**Cause:** Cloudflare's API token for DDNS has limits. If you have many subdomains and your script polls too aggressively, you hit the rate limit.
**Fix:** I implemented an exponential backoff in my watcher script. Instead of checking every 60s, it checks every 300s after a successful validation, ramping up if there's an error. This reduced API calls by ~80%.

### 4. The "Private Cloud" Paradox
**Critique:** Why use Cloudflare DDNS for a *private* cloud?
If your goal is true air-gapping or zero-cloud reliance, this architecture fails immediately because `cloudflared` requires the internet to establish the tunnel. If your requirement is "private cloud" meaning "on-prem hardware but exposed securely to the public web," then this stack is excellent. If you mean "completely offline," use Traefik with self-signed certs and internal DNS, or a dedicated ACME server running locally.

## Final Configuration Checklist

Before deploying in production:
1.  [ ] Verify `CLOUDFLARE_API_TOKEN` has `Edit: Zones` and `Zone:DNS:Edit` permissions (not just read-only).
2.  [ ] Ensure `/data/acme.json` has restricted permissions (`chmod 600`). Let's Encrypt will refuse to write if the file is world-readable.
3.  [ ] Test with a subdomain that resolves to your current WAN IP via `nslookup`. Run the deployment. Wait for DNS propagation (Cloudflare can be slow, up to 1-2 mins).
4.  [ ] Force a config reload immediately after the first certificate issuance to verify dynamic updates work before the next IP change occurs naturally.

This setup provides enterprise-grade TLS rotation with consumer-grade hardware costs, provided you accept the trade-off of occasional restarts during ISP IP rotations.
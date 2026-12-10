---
title: 'Deploying Traefik Reverse Proxy for Home Lab Services: Implementation Notes
  and Tradeoffs'
description: We evaluated Nginx Proxy Manager, Caddy, and Traefik for our home lab
  edge. We chose Traefik v2.10 (LTS) primarily because of its dynamic configuration
  via
pubDate: '2026-12-09'
author: Yash
tags:
- deploying
- traefik
- reverse
- proxy
slug: deploying-traefik-reverse-proxy-for-home-lab-services
---

We evaluated Nginx Proxy Manager, Caddy, and Traefik for our home lab edge. We chose Traefik v2.10 (LTS) primarily because of its dynamic configuration via Docker labels. It eliminates the need to edit static config files when spinning up new services. The tradeoff is higher memory usage compared to Nginx and a steeper learning curve for middleware configuration.

## Architecture and Prerequisites

**Environment:** Ubuntu 22.04 LTS, Docker Engine 24.0+.
**DNS Provider:** Cloudflare (Recommended for ACME DNS challenge).
**SSL Strategy:** Let's Encrypt via Traefik ACME provider.

We run Traefik as a standalone container with the Docker socket mounted. This allows it to detect new services via labels without restarting the proxy or writing config files manually.

## Deployment Configuration

Create `docker-compose.yml` in your home lab root directory (e.g., `/opt/traefik/`).

```yaml
version: '3'

services:
  traefik:
    image: traefik:v2.10
    container_name: traefik
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    networks:
      - proxy-net
    ports:
      - "80:80"
      - "443:443"
      # Enable dashboard on port 9000 (localhost only)
      - "9000:9000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      # Persist ACME certificates and configuration
      - ./certificates:/acme.json:rw
      - ./config/traefik.yml:/etc/traefik/traefik.yml:ro
      - ./logs:/var/log/traefik:rw
    environment:
      - TZ=UTC
      # Enable ACME storage for certificates
      - ACME_STORAGE=/acme.json
      # Disable public dashboard access by default, enable via middleware later
      - TRAEFIK_DASHBOARD=true
    command:
      - --providers.docker=true
      - --providers.docker.exposedByDefault=false
      - --entrypoints.web.address=:80
      - --entrypoints.websecure.address=:443
      - --certificatesresolvers.myresolver.acme.email=admin@example.com
      - --certificatesresolvers.myresolver.acme.storage=/acme.json
      - --certificatesresolvers.myresolver.acme.tlschallenge=true
      - --global.sendAnonymousUsage=false
    labels:
      - "traefik.enable=true"
      # Enable dashboard with basic auth middleware
      - "traefik.http.middlewares.dashboard-auth.basicauth.users=admin:$apr1$..." 
      # Note: Generate hash using 'htpasswd' or use docker secret injection for real password
    depends_on:
      - nginx-proxy

networks:
  proxy-net:
    driver: bridge
```

**Critical Config File (`config/traefik.yml`):**
We define global logging and middleware here to keep the command line clean.

```yaml
global:
  checknewversion: false
  sendanonymoususage: false
log:
  level: INFO
  filePath: /var/log/traefik/traefik.log
accesslog:
  filePath: /var/log/traefik/access.log
api:
  dashboard: true
  insecure: false
```

## SSL/TLS Management and ACME Setup

Traefik uses the HTTP-01 challenge by default. For home labs, this requires port 80 to be open on your router/firewall. If you prefer DNS validation (more secure against brute force), configure the ACME provider in `traefik.yml`:

```yaml
certificatesresolvers:
  myresolver:
    acme:
      email: admin@example.com
      storage: /acme.json
      dnsChallenge:
        resolvers:
          - 8.8.8.8
          - 1.1.1.1
        propagationSeconds: 30
```

**Important:** The `storage` path (`/acme.json`) must be writable. If you get "permission denied" errors, ensure the Docker volume is mounted as `rw`. In Docker Compose, we used `- ./certificates:/acme.json:rw`.

## Service Registration via Labels

When deploying a new container (e.g., Nextcloud), add these labels to your service definition:

```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.nextcloud.rule=Host(`nextcloud.example.com`)"
  - "traefik.http.routers.nextcloud.entrypoints=websecure"
  - "traefik.http.routers.nextcloud.tls.certresolver=myresolver"
  - "traefik.http.services.nextcloud.loadbalancer.server.port=80"
```

**Middleware Usage:**
If you need to add basic auth or rate limiting (e.g., for a public API), apply middleware in the router config:

```yaml
- "traefik.http.routers.api.middlewares=my-middleware"
```

Define middleware in your `traefik.yml` or via Docker labels (`traefik.http.middlewares.my-middleware...`).

## Failure Modes and Troubleshooting

### 1. ACME Certificate Renewal Fails
**Symptom:** Traefik logs show "ACME: Could not create challenge" or "http-01 challenge failed".
**Cause:** Firewall blocking port 80, or DNS propagation delay (Cloudflare DNS changes can take up to 60 seconds; wait time in config should be >30).
**Fix:** Check `curl -I http://your-domain.com` from outside your network. If it returns HTTP 200 OK with a redirect to HTTPS, the challenge might have passed. If blocked, open port 80 on the router/firewall.

### 2. Docker Socket Permissions Error
**Symptom:** Traefik container starts but cannot detect services. Logs show `permission denied` for `/var/run/docker.sock`.
**Cause:** Docker socket mounted as read-only or incorrect ownership.
**Fix:** Ensure `- /var/run/docker.sock:/var/run/docker.sock:ro`. If you need to write logs via socket, remove `:ro`. However, we recommend mounting the socket as read-only and writing logs to a volume.

### 3. Dashboard Access Denied
**Symptom:** 401 Unauthorized on port 9000.
**Cause:** Missing or incorrect Basic Auth middleware.
**Fix:** Use `htpasswd` to generate a hash for the admin user. Inject it into the environment variable `TRAEFIK_DASHBOARD_AUTH_USER` and password, or configure via Docker secrets.

### 4. Memory Usage Spikes
**Symptom:** Traefik container restarts frequently (OOMKilled).
**Cause:** Traefik v2 is memory hungry compared to Nginx. It holds connection state in memory.
**Fix:** Increase `--memory-swap` and `--memory` flags in Docker Compose. If running on K3s, ensure node resources are sufficient.

## Security Hardening

We do not expose the Traefik dashboard to the public internet. We mount a middleware for basic authentication.

1.  **Generate Hash:**
    ```bash
    htpasswd -nbB admin YourPassword > /tmp/.htpasswd
    cat /tmp/.htpasswd
    ```
2.  **Inject into Env Var:**
    In `docker-compose.yml`, use the hash in the `environment` section or configure via `traefik.http.middlewares.dashboard-auth.basicauth.users`.

3.  **Rate Limiting:**
    Add middleware to prevent DDoS attempts on public services:
    ```yaml
    - "traefik.http.routers.public.rule=Host(`api.example.com`)"
    - "traefik.http.middlewares.ratelimit.limitrate=10/minute"
    ```

## Critique of the Design Choice

**Pros:**
*   **Dynamic Routing:** No config reload needed when adding services. Just add labels to `docker-compose.yml`.
*   **Built-in SSL:** ACME integration is seamless; no need for manual cert management.
*   **Middleware Ecosystem:** Extensive built-in middleware (Rate limiting, Basic Auth, Redirects).

**Cons:**
*   **Resource Heavy:** Uses more RAM than Nginx or Caddy.
*   **Complexity:** Debugging routing rules can be verbose due to label-based configuration.
*   **Version Lock:** Traefik v2 is stable but v3 changes the config syntax significantly. We stick with v2 for now to avoid breaking existing services.

## Maintenance

Check logs regularly:
```bash
docker logs -f traefik | grep "error"
```

Verify certificate validity:
```bash
docker exec traefik curl -k https://your-domain.com
```

Monitor ACME storage size. If `/acme.json` grows too large, it indicates a potential issue with renewal logic or excessive certificates stored. Clean up unused certs if necessary.

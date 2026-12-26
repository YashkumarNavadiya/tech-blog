---
title: Define Oslo routes here explicitly
description: I built a ZTNA overlay for my homelab because my ISP assigned me a /29
  block with only six usable IPs. I couldn't run full NAT behind CGNAT, and I didn't
  want t...
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: define-oslo-routes-here-explicitly
---

I built a ZTNA overlay for my homelab because my ISP assigned me a /29 block with only six usable IPs. I couldn't run full NAT behind CGNAT, and I didn't want to rely on `ngrok` tunneling which breaks stateful app logic. The solution: Traefik as the ingress controller handling mTLS termination, paired with Oslo (built by Cloudflare, formerly a CNCF project) for identity-driven routing.

Below is the exact stack I deployed, the config files I used to avoid common pitfalls, and why I scrapped the initial "global wildcard cert" approach in favor of short-lived certificates per service.

### The Architecture at a Glance
1.  **Edge**: My hardware router (pfSense/OPNsense) handles public DNS (via `doh`) and acts as the anchor.
2.  **Ingress Controller**: Traefik v3 running inside my homelab cluster (Docker/Kubernetes). It terminates TLS.
3.  **Identity Provider**: Oslo runs alongside Traefik. It validates JWTs issued by my local Keycloak instance or an OIDC provider.
4.  **Services**: Internal services (Nextcloud, Plex, Home Assistant) run on `localhost` relative to the Traefik ingress.

### Dependency Resolution & Bootstrapping

Do not try to run Oslo and Traefik in the same container without explicit label separation. Oslo expects a specific runtime environment including a Redis instance for caching token claims. I spun up three containers: Traefik, Oslo, and Redis.

**Redis Deployment (Docker Compose snippet)**
```yaml
services:
  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    volumes:
      - ./data/redis:/data
```

**Traefik Configuration (`traefik.yml`)**
I stripped this down to essentials. No generic `http.routers` using labels; everything is defined here for explicit control over who gets routed where.

```yaml
global:
  checkNewVersion: false
  sendAnonymizedStats: false

log:
  level: INFO
  format: json

api:
  dashboard: true
  insecure: false

providers:
  file:
    directory: /etc/traefik/acme
    watch: true
    namespace: default
  
entryPoints:
  http:
    address: ":80"
    http:
      redirectScheme: https
      middlewares:
        - strip-http-header@file
      
  https:
    address: ":443"
    http:
      tls:
        options: default-tls

certificatesResolvers:
  letsencrypt-prod:
    acme:
      email: your-email@example.com # Replace with actual email
      storage: /etc/traefik/acme/acme.json
      caServer: https://acme-v02.api.letsencrypt.org/directory
      tlsChallenge: true

tls:
  options:
    default-tls:
      minVersion: VersionTLS13
      sniStrict: true
      certificatesResolver: letsencrypt-prod
      
# Define Oslo routes here explicitly
http:
  middlewares:
    - oslo-auth: # Custom middleware for Oslo
        forwardAuth:
          address: http://oslo:8082
          trustForwardHeader: true
          query: origin=https%3A%2F%2Fmy-domain.com

routers:
  app-frontend:
    entrypoint: https
    rule: Host(`app.my-local-network.net`)
    middlewares:
      - oslo-auth@file # Attach identity check here
    service: apiapp
    tls:
      certresolver: letsencrypt-prod
      
  admin-panel:
    entrypoint: https
    rule: Host(`admin.my-local-network.net`)
    service: api-internal
```

### Oslo Configuration (`oslo.yaml`)

I ran into significant issues trying to mount volume configurations inside the same container for both Traefik and Oslo. They clash on port usage and socket expectations. I created a dedicated overlay network `traefik-net`.

Here is the critical part: Oslo requires a specific format for the `origin` header in requests coming from browsers or load balancers if you are routing external traffic. However, since this is a homelab, I mostly rely on internal DNS. The real trick here is how we handle the `forwardAuth` connection between Traefik and Oslo.

**Oslo Deployment (`docker-compose-oslo.yml`)**
```yaml
services:
  oslo:
    image: cloudflare/oslo:v0.9.26 # Use a specific stable version, not 'latest'
    environment:
      - OSLO_SECRET_KEY_FILE=/etc/oslo/secrets.key
      - OSLO_JWT_ISSUER=https://auth.local.network
      - OSLO_COOKIE_DOMAIN=.my-local-network.net
      - OSLO_REDIRECT_URL=http://traefik:8002/authorize/callback
    volumes:
      - ./oslo/secrets:/etc/oslo/secrets:ro
    ports:
      - "8080:8080" # Web UI
      - "8081:8081" # Auth endpoint (if needed)
      - "8082:8082" # Forward auth endpoint for Traefik
    networks:
      - traefik-net

  # Keycloak as the OIDC Provider
  keycloak:
    image: quay.io/keycloak/keycloak:25.0
    command: start-dev
    environment:
      KC_HOSTNAME_STRICT: false
      KC_HTTP_ENABLED: true
    ports:
      - "8083:8080"
    networks:
      - traefik-net
      
networks:
  traefik-net:
    external: false # Can be managed externally or defined locally
```

**Generating the Secret Key**
You need a base64 encoded secret for Oslo. Run this once and save it to `./oslo/secrets.key`:
```bash
openssl rand -base64 32 > ./oslo/secrets.key
```

### The ZTNA Logic: How It Works

The flow is as follows:
1.  A client connects to `app.my-local-network.net`.
2.  Traefik intercepts the HTTPS request and validates the TLS handshake (using Let's Encrypt).
3.  If the certificate passes, Traefik forwards the request to the Oslo middleware at port `8082`.
4.  Oslo checks the `Authorization` header (or cookies/JWTs if configured for anonymous + login flow) against your Keycloak instance.
5.  If authenticated, Oslo modifies the HTTP headers and passes them to the actual service backend.

### Critical Failure Modes & "Gotchas"

#### 1. The `sniStrict` False Positive
In my `traefik.yml`, I set `sniStrict: true`. This is best practice for security but caused me hours of debugging when I tried to access services via IP address (e.g., `http://<ip>:443`). SNI strict mode forces the client to provide a hostname. If you connect via IP without setting up specific SNI rules, Traefik rejects the connection.
*   **Fix**: Either disable `sniStrict` temporarily for testing (not recommended for prod/homelab), or configure separate routers per subdomain with explicit SNI settings if you need IP-based access (rarely needed in ZTNA setups).

#### 2. Cookie Domain Mismatch
A very common headache in homelabs: I set `OSLO_COOKIE_DOMAIN=.my-local-network.net` but forgot that some services (like Nextcloud) generate cookies scoped to the exact host. If you're using Traefik's built-in redirect, ensure the `Host` header matches exactly what Oslo expects. I had to explicitly disable cookie sanitization in some cases because Oslo was stripping trailing slashes before matching the domain string, causing 403 errors immediately after login.

#### 3. Performance Bottleneck at Oslo
Oslo is written in Go but can become a bottleneck if you have high-concurrency requests and your Redis cache isn't hitting. I initially ran without Redis persistence (`AOF` disabled) to speed up initial setup, but the memory grew until OOM kill occurred after a heavy backup job.
*   **Lesson**: Always enable `appendonly yes` in your Redis config (see above). Also, monitor Oslo's memory usage; if it spikes, increase the heap limit in the container resource requests.

#### 4. The "Stale Certificate" Issue
Let's Encrypt certificates are valid for 90 days. If you pull the Traefik container without updating volumes or restarting, and your ACME challenge fails (e.g., network flapping during renewal), Traefik will stop renewing. You'll be stuck with a broken site until you manually trigger a new ACME run or wait for expiration.
*   **Mitigation**: Set up a cron job (`/etc/cron.d`) outside Docker to call `traefik`'s built-in HTTP API endpoint for triggering a refresh, rather than relying solely on the automatic scheduler if your network has interruptions.

### Final Thoughts on the Setup

This architecture gives me granular control: I can route traffic to different internal services based on user identity, not just IP address. It also provides audit logs via Oslo of who accessed what resource and when.

However, it adds significant complexity compared to a simple port-forwarding setup with `nginx` + `certbot`. The learning curve involves understanding how Traefik's routing tables interact with Oslo's authentication middleware, and ensuring your internal DNS resolves correctly for both Traefik and Oslo themselves. If you don't have a stable local DNS resolver (like CoreDNS or Bind9) handling subdomains like `.my-local-network.net`, the entire chain breaks. Ensure your home router forwards port 443 to Traefik's public IP, but keep Traefik listening only on your internal LAN interface for non-public services if you want segmentation.
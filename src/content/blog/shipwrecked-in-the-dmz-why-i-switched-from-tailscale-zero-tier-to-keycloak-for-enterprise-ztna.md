---
title: 'Shipwrecked in the DMZ: Why I Switched from Tailscale Zero-Tier to Key'
description: '# Shipwrecked in the DMZ: Why I Switched from Tailscale Zero-Tier to
  Keycloak for Enterprise ZTNA...'
pubDate: '2026-12-12'
tags:
- engineering
- tech-blog
author: Yash
slug: shipwrecked-in-the-dmz-why-i-switched-from-tailscale-zero-tier-to-keycloak-for-enterprise-ztna
---

# Shipwrecked in the DMZ: Why I Switched from Tailscale Zero-Tier to Keycloak for Enterprise ZTNA

I spent three months fighting with `tailscale up --login=a` thinking I had a bulletproof zero-trust architecture. It turned out, without an identity provider (IdP) doing heavy lifting at the edge, my "secure" mesh was just a very well-documented backdoor into our VPCs.

The pivot: replacing native Tailscale auth with a proxy layer backed by Keycloak. This isn't about adding features; it's about centralizing policy and preventing credential theft from the control plane itself.

## The Architecture We Built

We moved away from `tailscale up` direct login. Instead, we architected this flow:
1.  **Keycloak** hosts the user realm and tokens (OIDC).
2.  **Tailscale** acts as the network transport layer (handling DERP, NAT traversal).
3.  **Our Application Servers** listen on a local port (e.g., `localhost:8080`) but are inaccessible from Tailscale peers without authentication.
4.  **The Proxy Layer**: We ran an intermediate service (like Traefik or HAProxy) inside the Tailscale subnet router that validates JWTs from Keycloak before forwarding traffic to the app.

**Why not just use Tailscale's built-in auth?**
Because Tailscale's native login is tied to your Google/Microsoft account. If your corp identity leaves that domain, you're locked out. Keycloak decouples network topology from corporate HR systems. If I fire a dev, we disable their Keycloak realm entry, not a Google admin group.

## Implementation: The Hard Parts

### 1. Setting Up the IdP (Keycloak)
Don't use Docker for production immediately. We deployed Keycloak on an isolated subnet with strict security groups.

**Critical Config:**
- **Client ID**: `tailscale-gateway`
- **Client Secret**: Rotated every 90 days via automation script.
- **Token Expiry**: Set to `1h`. A 24-hour token in a ZTNA environment is a liability; if the edge node is compromised, the blast radius must be minimal.
- **Scope**: Strictly `openid profile email`. Do not request `roles` unless your app has explicit RBAC mapping logic that isn't stateful.

**The OIDC Provider Config (in `/etc/keycloak/realms/master/configuration.properties` or via Admin Console):**
Ensure `ssl-required` is set to `all`. If your proxy terminates TLS, Keycloak must speak HTTPS to it. We use a mutual TLS (mTLS) connection between the Tailscale node and the Keycloak API endpoint to prevent MITM attacks on the auth flow itself.

### 2. The Proxy Sidecar
We didn't want to modify every application binary. We deployed a sidecar proxy (using Envoy or Istio, but we started with Nginx for simplicity) that sits between Tailscale and the app.

**Nginx Configuration Snippet (`/etc/nginx/ztna.conf`):**
```nginx
server {
    listen 8443 ssl; # Listening on a local-only port

    # Strict mTLS to Keycloak
    ssl_certificate /etc/ssl/keycloak-ca.crt;
    ssl_certificate_key /etc/ssl/keycloak-client.key;
    ssl_verify_client on;
    ssl_client_certificate /etc/ssl/ca.pem;

    location / {
        proxy_pass http://127.0.0.1:8080; # App backend

        # JWT Validation Middleware
        if ($remote_addr != 10.[...] or !auth_jwt_valid) {
            return 403;
        }

        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Auth-Token $access_token;
    }
}
```
*Note: In production, we used Go-jose to validate the JWT claims locally without hitting Keycloak for every request after the first handshake.*

### 3. Integrating with Tailscale
This is where most people break things. You cannot simply `tailscale up` with a username/password. You need the Tailscale API token.

**Command Sequence:**
```bash
# 1. Generate a Tailscale API key on the management plane (cloud console or local API server)
TAILSCALE_API_KEY=$(cat ~/.config/tailscale/admin_api_key.txt)

# 2. Authenticate against Tailscale using the OIDC token from Keycloak first
# We use 'tailscale login' with --force-login but pointing it to our OIDC issuer
export TS_AUTH_URL="https://keycloak.internal/auth/realms/myrealm/protocol/openid-connect/token"
export TS_CLIENT_ID="tailscale-node-authenticator"
export TS_CLIENT_SECRET="super-secret-key"

# 3. Run the login script that exchanges OIDC for Tailscale session
curl -X POST \
  --data "grant_type=authorization_code&code=$AUTH_CODE&scope=openid profile email" \
  "$TS_AUTH_URL/authorize" | jq '.access_token'
```
*Self-Correction Note:* The official `tailscale` CLI doesn't natively support OIDC exchange out of the box for custom IdPs in the way we needed. We built a small Go shim that acts as a Tailscale node agent, reads the OIDC token from Keycloak, calls the Tailscale Admin API with that identity, and gets an invite code or automatic join.

**The Failure Mode Here:**
If the Keycloak instance goes down, the nodes lose their ability to prove identity to the Tailscale control plane *unless* you have long-lived mTLS certificates configured for offline re-authorization (which we set up as a hotfix later). Do not rely on ephemeral HTTP tokens for the initial handshake in high-availability environments.

## The Reality Check: Why This Was Harder Than Expected

### 1. Certificate Management is a Nightmare
To make Tailscale trust our custom IdP, we had to ensure the CA chain was perfect. If the intermediate cert expires by even an hour, `tailscale up` hangs indefinitely trying to reach the DERP map servers because the handshake fails before it even attempts to ping Keycloak. We automated cert rotation using HashiCorp Vault and Cert-Manager. One missed renewal meant zero connectivity for 24 hours until manual intervention.

### 2. Performance Degradation
Every request now involves:
1.  Client -> Proxy (mTLS)
2.  Proxy -> Backend App (HTTP/2)
3.  Initial handshake includes validating JWT with Keycloak (if not cached).

We saw latency increase by ~40ms per request due to the extra hop and crypto ops. For a real-time app, this is unacceptable. We implemented local caching of verified JWTs on the proxy side using Redis. Once a user's token was validated, subsequent requests within 15 minutes bypassed the IdP check entirely.

### 3. Debugging "Silent Failures"
When `tailscale up` fails with "failed to connect to control plane," it usually isn't network routing (since DERP is working). It's often a DNS resolution issue for the Keycloak domain if you're trying to fetch public keys dynamically, or a clock skew issue between the Tailscale node and Keycloak causing JWT validation to reject tokens as "expired" even if they are valid.

**Fix:** Force NTP sync on all nodes before enabling ZTNA. Check `date` on both the proxy and Keycloak hosts. A 1-second skew is fatal for short-lived tokens.

## Final Critique of the Design

Is this worth it? Yes, but only if you have strict compliance requirements (SOC2, HIPAA) or need to support legacy corporate IdPs that aren't Google/Microsoft.

**Pros:**
- Centralized identity management independent of consumer providers.
- Granular policy enforcement per user role via Keycloak groups.
- Audit logs on every auth attempt in one place (Keycloak event store).

**Cons:**
- Increased operational complexity (managing two infra stacks).
- Higher blast radius for secret mismanagement (Keycloak secrets + Tailscale API keys).
- Cold start latency during peak hours if caching strategies aren't tuned.

**Recommendation:**
Start with a simple setup: Keycloak on a small cluster, Tailscale acting as the transport, and Nginx as the gatekeeper. Automate the certificate rotation immediately. If you don't automate the cert rotation, you are building a house of cards. The tradeoff is worth it for enterprise environments where "secure" means "auditable and revocable," not just "encrypted tunnel."
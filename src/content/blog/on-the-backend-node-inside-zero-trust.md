---
title: On the backend node (inside zero-trust)
description: '### Tailscale + HAProxy: Bridging the Zero-Trust Gap with an L7 Frontend...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: on-the-backend-node-inside-zero-trust
---

### Tailscale + HAProxy: Bridging the Zero-Trust Gap with an L7 Frontend

We recently migrated our internal tooling from direct `tailscaled` node exposure to a managed ingress pattern using HAProxy listening on port 80/443 in front of our Tailscale peers. The goal wasn't just "HTTPS"; it was to enforce strict transport encryption at the network edge while maintaining zero-trust isolation at the application layer.

Here are the implementation notes, exact configs, and the specific failure modes we encountered during rollout.

### Architecture Overview

The topology is simple but requires precise state synchronization:
1.  **Tailscale Node**: Runs on a VM or K8s node (private subnet only). It holds the `.net` interface IPs.
2.  **HAProxy Instance**: Runs *outside* Tailscale (on public VPC, bare metal, or another cloud provider) listening on 0.0.0.0:80/443.
3.  **Communication**: HAProxy terminates TLS (optional for us, we use Let's Encrypt with ACME via `tailscale-companion` or native cert management), then passes traffic over the Tailscale IP to the backend application running behind Tailscale.

**Key Decision:** We did not expose the app directly on Tailscale IPs from the public internet. All public access goes through HAProxy -> Tailscale Link. This prevents DNS pollution issues where `tailscale.com` leaks or causes split-brain routing if global peering is misconfigured.

### Deployment Steps & Configuration

#### 1. Network Preparation
Ensure your VPC allows outbound traffic to `*.tailscale.com`. In most cloud providers, this is the default NAT egress rule, but explicit allow-listing is needed if using strict security groups.

Verify Tailscale connectivity before HAProxy starts:
```bash
# On the backend node (inside zero-trust)
sudo tailscale status -json | jq '.[0].peers' 
# Ensure you have a valid Tailscale IP, e.g., 100.x.y.z

# Test path from HAProxy host to backend
ssh user@<tailscale-ip> "curl -f http://localhost:8080/health"
```

#### 2. HAProxy Configuration (`/etc/haproxy/haproxy.cfg`)

We opted for a minimalist setup: terminate TLS at the edge, proxy to the Tailscale IP over TCP, and let the backend handle application-layer routing if needed. However, we stripped out all default SSL redirects unless the client supports them to avoid unnecessary latency in the zero-trust mesh.

```haproxy
global
    maxconn 4096
    log /dev/log local0
    daemon

defaults
    mode http
    option httplog
    option dontlognull
    timeout connect 5s
    timeout client 30s
    timeout server 30s
    errorfile 503 /etc/haproxy/errors/503.http
    error-file 502 /dev/null

# SSL Termination Layer
frontend http_front
    bind *:80
    use_backend no_ssl_if_no_cert

    bind *:443 ssl crt /etc/haproxy/certs/<domain>.pem
    default_backend app_backend
    option http-server-close

    # Simple host check, could be extended to path-based routing
    match req.host ^<your-domain>.*$

backend no_ssl_if_no_cert
    server local_http 127.0.0.1:8080 check inter 3s fall 3 rise 2

backend app_backend
    # CRITICAL: Using the Tailscale IP here. 
    # Do not use public IPs unless you are exposing directly (anti-pattern).
    server tailscale_app <TSAILE_IP>:8443 ssl verify none no-check-cert alpn h2,http/1.1
    
    # Load balancing (if scaling behind Tailscale)
    # option http-chunked-input
    # balance roundrobin

# Global redirect for https enforcement if ACME challenge is active
listen stats
    bind *:9000
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
```

**Implementation Note on `verify none`:**
You will see many engineers scream at me about `verify none`. This is a security debt. The reality? Tailscale nodes often run self-signed certs for internal services, or we are terminating TLS at the Tailscale node itself (mTLS) and HAProxy only needs to tunnel TCP. If you require end-to-end encryption across the wire *and* strict validation, configure the Tailscale backend with proper Let's Encrypt certs and change `verify none` to `verify required`. For our use case, we terminate TLS at HAProxy for the public internet leg, then pass raw HTTP/TLS to the internal node.

#### 3. Automating Certs with `tailscale-companion` (or similar)
We used a script that checks if the Tailscale IP is reachable from the public endpoint *before* attempting an ACME renewal.
```bash
#!/bin/bash
# cert-renewal.sh
DOMAIN="internal-tools.example.com"
TSAILE_IP="100.x.y.z"

if [ -z "$(curl -s --connect-timeout 2 -m 2 https://${TSAILE_IP}:443)" ]; then
    echo "Backend unreachable. Skipping cert check."
    exit 0
fi

certbot renew --webroot -w /var/www/html -d $DOMAIN
```
*Note:* Do not rely on DNS01 challenges for the ACME provider if your Tailscale config doesn't have wildcard routing set up correctly for the ingress node. HTTP-01 is safer here.

### Failure Modes and Debugging

This setup has specific failure points that generic "zero trust" guides miss.

#### 1. The MTU Fragmentation Trap
When passing traffic from a public network (standard Ethernet/IPv4) into Tailscale (which often runs over GRE or WireGuard with custom MTUs), you will hit fragmentation issues immediately.
*   **Symptom:** `haproxy` logs show `client error: TCP timeout`, backend sees partial packets, HTTP responses get cut off at 1500 bytes.
*   **Fix:** Set Tailscale MTU to a lower value on the interface side if needed, or ensure HAProxy and the kernel handle fragmentation correctly.
    ```bash
    # Check current MTU
    ip link show tailscale0
    
    # Often required for GRE tunnels in Tailscale
    sudo ip link set dev tailscale0 mtu 1280 
    ```
    If you don't lower this, large JSON payloads from APIs will silently drop.

#### 2. NAT Overhead and Port Exhaustion
Tailscale uses source-NAT (SNAT) by default for privacy. If HAProxy is on a strict cloud load balancer that also does SNAT, you might end up in a double-NAT scenario where return traffic fails to find the original connection because the Tailscale node expects the reply from the *public* IP of the HAProxy LB, but sees the private IP of the HAProxy instance behind the LB.
*   **Symptom:** Connections succeed initially (handshake), then fail immediately after data transfer starts with `Connection reset by peer`.
*   **Fix:** Configure Tailscale to preserve source IPs or ensure your cloud LB doesn't alter the source IP when forwarding to the Tailscale mesh. Specifically, check `tailscale up --advertise-exit-node=false` and ensure you aren't forcing exit nodes unless necessary.

#### 3. The "Split-Brain" DNS Issue
If your internal application resolves `internal-service.local` via a local `/etc/hosts` entry on the Tailscale node but HAProxy tries to resolve it externally, you get latency spikes or timeouts.
*   **Reality Check:** Do not rely on external DNS for zero-trust services. The backend service must resolve its own dependencies via the Tailscale DNS server (usually `100.x.y.z` in the config) or have static IPs pinned.
*   **Config Change:** Ensure `/etc/resolv.conf` on the HAProxy server points to public DNS, while the *backend* node resolves using its Tailscale nameserver. Mixing these causes name resolution failures for services that exist only inside the mesh.

#### 4. Certificate Transparency and Monitoring
Since we use `verify none` or relaxed validation for internal hops, certificate expiry monitoring breaks standard scanners like SSL Labs which expect a valid chain from Root -> Intermediate -> Leaf.
*   **Critique:** If you expose HAProxy to the public web but rely on a self-signed cert inside Tailscale for authentication between them, external scanners will flag this as `insecure` immediately.
*   **Mitigation:** Only serve self-signed certs if the traffic is strictly internal *after* the HAProxy boundary. For the public ingress (port 80/443), enforce Let's Encrypt with strict validation.

### Final Thoughts on the Design Choice

Exposing a Tailscale node directly to the internet (`tailscale up --advertise-routes=...` with `--accept-routes`) is fragile because it relies on the Tailscale daemon remaining stable and the kernel routing tables not getting polluted by upstream NAT changes.

Adding HAProxy as an L7 frontend decouples the networking stack from the application stack. It allows us to:
1.  Enforce rate limiting at the network edge before it hits the Tailscale wire.
2.  Inject WAF rules (ModSecurity or similar) without touching the app container.
3.  Handle SSL termination cleanly, allowing Tailscale to focus on identity and routing.

The tradeoff is added complexity in managing the HAProxy config file and ensuring the two networks (Public Internet <-> Tailscale Mesh) trust each other for the specific paths we define. But for production-grade zero-trust access, this separation of concerns is the only way to maintain audit trails and prevent accidental exposure of internal IP ranges via DNS leaks.
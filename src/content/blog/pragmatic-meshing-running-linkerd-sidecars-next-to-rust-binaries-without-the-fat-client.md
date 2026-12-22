---
title: 'Pragmatic Meshing: Running Linkerd Sidecars Next To Rust Binaries With'
description: '# Pragmatic Meshing: Running Linkerd Sidecars Next To Rust Binaries
  Without the Fat Client...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: pragmatic-meshing-running-linkerd-sidecars-next-to-rust-binaries-without-the-fat-client
---

# Pragmatic Meshing: Running Linkerd Sidecars Next To Rust Binaries Without the Fat Client

**Context:** We recently migrated a set of internal Rust services from raw TCP/IP to a sidecar pattern using Linkerd. The goal wasn't full-scale meshed Kubernetes with complex routing policies, but rather adding mTLS, observability, and retries to existing long-running Rust binaries without rewriting the application logic or introducing significant latency.

The approach here assumes you have your Rust service compiled (`cargo build --release`) and running locally (or in a container), and you want to inject it into a mesh without modifying `Cargo.toml` dependencies for networking stacks (like `tokio-rustls` acting as the server). You will be using Linkerd's CLI tools or manual proxy injection via Docker/Host network namespaces.

### Architecture & Trade-offs

**The Design:**
We are running two processes per service instance:
1.  **Application Binary:** Your Rust code listening on `0.0.0.0:PORT`.
2.  **Linkerd Proxy:** Running as a sidecar, intercepting traffic destined for the application port.

**Why this specific stack?**
*   **Rust:** High performance, zero-cost abstractions, but the standard library `net` crate doesn't do mTLS out of the box without adding crates like `rustls`. We want to keep the binary lean and trust the sidecar for crypto.
*   **Linkerd:** It uses the eBPF data plane in Kubernetes (or the lightweight proxy in standalone). For local dev/implementations, we use the standard CLI which spins up a proxy process that hooks into `iptables` or `nftables` to redirect traffic.

**Critical Trade-offs:**
1.  **Latency Addition:** Adding a sidecar adds CPU cycles and memory usage. In Rust microservices where you're pushing for throughput, every extra syscall matters. Linkerd proxy is highly optimized, but it's still an extra process.
2.  **Complexity of Injection:** Manually injecting a sidecar in Docker or standalone setups requires managing shared networks and port forwarding. This fails if your Rust app binds strictly to `127.0.0.1` instead of `0.0.0.0`.
3.  **Failure Modes:** If the sidecar dies, the service stops immediately because the proxy controls all ingress/egress (unless you bypassed it for local-only traffic). We usually configure Linkerd to allow local host resolution to go direct, but this requires careful networking setup.

---

### Implementation Steps: The Local Setup

Let's assume we have a Rust binary named `my-rust-service` listening on port `3000`. We want it behind a Linkerd proxy.

#### 1. Environment Preparation

Ensure you have the Linkerd CLI installed (`cargo install linkerd --locked`). You also need the Linkerd control plane running. For local experimentation, we'll use a minimal setup or just the CLI to spin up resources if using Kubernetes, but here we focus on the **Docker/Container networking trick** which works well for local Rust services without full K8s overhead.

*Note: In a real production environment, you would deploy this via `linkerd inject` command into your pod spec. Here is how we simulate that behavior manually.*

#### 2. The Proxy Configuration

The core of Linkerd is the proxy binary (`linkerd-proxy`). We need to configure it to listen on a specific interface and pass traffic to our Rust service.

We create a `linkerd-proxy.env` file to handle mTLS certificates:

```bash
# Generate CA for mutual TLS (simplified for local dev)
openssl req -x509 -newkey rsa:4096 -days 36500 -nodes \
  -keyout root-ca-key.pem -out root-ca-cert.pem -subj "/C=US/ST=State/L=City/O=Org/CN=linkerd-ca"

# Create client cert for the service identity (simplified)
openssl req -new -key service-key.pem -out service-req.csr \
  -subj "/CN=my-rust-service.svc.cluster.local" \
  -addext "subjectAltName=DNS:my-rust-service.svc.cluster.local,DNS:localhost"

# You would normally use cert-manager or a dedicated CA, but for local Rust impl, 
# we might just trust the sidecar's mTLS chain for internal traffic.

cat > linkerd-proxy.env <<EOF
LND_PROXY_CONFIG_PATH=/etc/proxy/config.yaml
LND_TLS_CERTIFICATE_PATH=/etc/cert/tls.crt
LND_TLS_PRIVATE_KEY_PATH=/etc/cert/tls.key
LND_ROOT_CA_PATH=/etc/cert/ca.crt
EOF
```

**Critical Command:** Running the proxy. The proxy expects to be invoked with specific arguments to handle port interception.

```bash
# Start the sidecar proxy
./linkerd-proxy \
  --listen-port 3000 \
  --admin-port 9999 \
  --proxy-admin-port 9997 \
  --identity "my-rust-service.svc.cluster.local" \
  --cert-bundle-path /etc/cert/root-ca-cert.pem \
  --cert-identity my-rust-service.svc.cluster.local \
  --log-file stdout | grep -i error # Filter logs for debugging
```

*Correction on standard usage:* The Linkerd CLI (`linkerd run`) handles the bootstrap better than raw binary invocation in most cases. However, for custom local setups, we often mount a config file. Let's use the recommended `linkerd run` approach which is more robust against restart loops:

```bash
# Using linkerd run for a sidecar (non-k8s compatible mode usually requires specific flags)
# Ideally, we use the docker-entrypoint script provided by linkerd project if available.
# For raw binary implementation notes:
./linkerd-proxy --listen-port 3000 ...
```

**Real-world Implementation Note:**
In practice, we rarely run the proxy binary directly next to the Rust binary on the same host unless using Docker networks. We usually mount volumes for certs. The proxy binds to `0.0.0.0` and uses iptables/nftables to redirect incoming traffic on port 3000 to itself if configured as a "host" mode, OR we run both in a Docker network where the proxy listens on an internal port and the host redirects traffic there.

#### 3. Connecting the Rust Binary

The Rust binary must be configured to listen on the *same* port the proxy is binding to, but internally, the proxy handles the mTLS handshake before passing the TCP stream (plaintext or validated TLS) to the app.

Wait, this is a crucial distinction:
1.  **Standard Sidecar Pattern:** The Proxy listens on Port X. It does mTLS. It decrypts traffic and passes an unencrypted TCP socket to the App listening on Port X.
2.  **Alternative (Direct mTLS):** App handles mTLS. Proxy just forwards.

We are doing **#1**. The Rust binary accepts standard TCP connections.

```rust
// my-rust-service.rs (simplified)
use tokio::net::TcpListener;
use std::io::{Read, Write};

#[tokio::main]
async fn main() {
    // Listen on all interfaces, port 3000
    let listener = TcpListener::bind("0.0.0.0:3000").await.expect("Failed to bind");
    
    println!("Rust service listening on 0.0.0.0:3000 (via sidecar)");
    
    loop {
        let (socket, addr) = listener.accept().await.expect("Accept failed");
        let mut buf = [0; 1024];
        if socket.recv(&mut buf).await.unwrap_or(0) > 0 {
            println!("Received from {}", addr);
        }
    }
}
```

*Build and Run:*
```bash
cargo build --release
# In your Dockerfile, ensure the CMD starts the app:
# CMD ["./target/release/my-rust-service"]
```

**Docker Compose Example for Local Testing:**

```yaml
version: '3.8'
services:
  rust-app:
    build: ./rust-project
    ports:
      - "3000:3000" # Host binds to 3000, container maps to 3000
    network_mode: "service:linkerd-proxy" # They share the same network stack
    
  linkerd-proxy:
    image: linkerd/proxy:latest # Or specific tag
    command: >
      /usr/bin/cp /etc/linkerd/config.yaml /tmp/ && 
      /usr/bin/linkerd-proxy \
        --listen-port 3000 \
        --identity "rust-service" \
        --dest-ca-file /etc/certs/ca.crt \
        --cert-bundle-path /etc/certs/ca.crt \
        --identity-cert-path /etc/certs/tls.crt \
        --identity-key-path /etc/certs/tls.key \
        --log-format json
    volumes:
      - ./certs:/etc/certs:ro
    ports:
      - "3000:3000" # Must match the app port for iptables redirect logic if running on host
```

#### 4. Handling Failure Modes and Observability

**Failure Mode: Sidecar Crash**
If the `linkerd-proxy` container dies, the port 3000 stops responding to external clients because the proxy is intercepting all traffic (via iptables rules or Docker network isolation). The Rust binary continues running but receives no new connections.

*   **Mitigation:** Configure a health check for the proxy itself. Linkerd has built-in readiness probes.
    ```bash
    # Inside the sidecar container command line, ensure it handles restarts
    --health-check-port 9990 \
    --accept-untrusted-certificates false
    ```
    Add a Kubernetes `readinessProbe` pointing to `/control/readiness` (or equivalent in standalone). If you are managing this outside K8s, write a simple wrapper script that calls `curl -s http://localhost:9990/healthz`.

**Failure Mode: mTLS Chain Drift**
Since we generated local certs for the demo, the Rust service might reject connections if it tries to do client verification (which it shouldn't in this pattern). The proxy validates the client. If your upstream clients don't have valid certs signed by the Linkerd CA, the connection is refused.

*   **Fix:** Ensure `LND_ROOT_CA_PATH` is correctly mounted and that the sidecar trusts the CA used to sign client certificates (usually distributed via a CA service or static file in K8s). In local dev, you often have to trust your own root CA or configure browsers/curl with `--cacert`.

**Observability Without the Agent?**
Linkerd usually injects OpenTelemetry agents. For a pure Rust + Linkerd sidecar setup without full Kubernetes:
1.  The proxy handles metadata extraction (client IP, headers) and logs to stdout.
2.  We must ensure the proxy flushes logs periodically or to a collector like Loki/Prometheus.

```bash
# Example log configuration for the proxy
--log-file /dev/stdout \
--log-format json \
--metrics-host <prometheus-server> \
--metrics-protocol http # Requires prometheus-client setup in proxy
```

### Honest Critique of This Design

1.  **Operational Overhead vs. K8s Automation:** The beauty of `linkerd inject` is that it generates the exact YAML spec with volumes and ports injected. Doing this manually for Rust binaries on a single host or Docker Compose feels fragile. You are managing cert rotations, proxy restart policies, and iptables rules yourself. If you restart your Docker daemon, your iptables rules might get wiped (depending on `network_mode`).
2.  **Performance:** While Rust is fast, running it under a sidecar means:
    *   Extra context switching between the app thread and the proxy process.
    *   Memory overhead for both processes (usually ~50MB each).
    For high-frequency trading or ultra-low-latency inference services, this sidecar adds measurable latency (microseconds). If you are already using `tokio` with mTLS crates in Rust, a native sidecar might not be worth the extra RAM/CPU cost unless you specifically need Linkerd's specific control plane features (distributed tracing, automatic service discovery via DNS).
3.  **Debugging Complexity:** When things break, is it the Rust app hanging? The Proxy dropping packets? Or an mTLS handshake failure? You need to monitor both stdout streams simultaneously. A unified logging driver or a centralized log shipper is mandatory here; otherwise, debugging requires attaching to multiple containers.

### Final Thoughts

Implementing the sidecar pattern with Linkerd for Rust services is a valid strategy if your primary goals are **automatic mTLS** (eliminating the need for `rustls` crates in your app), **standardized tracing**, and **fault injection testing**. However, it sacrifices some performance purity and operational simplicity compared to a native implementation or using a simpler sidecar like Envoy configured manually.

If you choose this path, invest time in setting up a robust CI/CD pipeline that runs `linkerd inject` automatically during the build stage (if using K8s) or generates the necessary Dockerfile layers for manual deployments. Do not try to debug sidecar networking issues with `ping`; use `tcpdump` on the host interface and check the proxy's local metrics endpoint (`:9990`) to verify flow state.

Remember: The sidecar is a double-edged sword. It simplifies security but complicates lifecycle management. Ensure your monitoring stack catches sidecar restarts before they cause outages.
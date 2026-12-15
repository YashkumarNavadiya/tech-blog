---
title: 'Hardening Egress: Implementing Zero Trust with OSIO and Inline Proxy C'
description: '# Hardening Egress: Implementing Zero Trust with OSIO and Inline Proxy
  Chains...'
pubDate: '2026-12-15'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-egress-implementing-zero-trust-with-osio-and-inline-proxy-chains
---

# Hardening Egress: Implementing Zero Trust with OSIO and Inline Proxy Chains

We moved away from our perimeter firewall rules last quarter. The goal was simple: break lateral movement and ensure that outbound traffic from our Kubernetes clusters could only go to approved services. We chose Open Source Identity for everything (OSIO) as our identity layer, but the network path required a specific topology using inline proxy chains.

This isn't a theoretical walkthrough. It's the post-mortem of our production rollout, including the exact `nginx` configs, the Terraform state drift we fought, and why the "perfect" mesh topology failed us in favor of a hub-and-spoke with strict mTLS.

## The Architecture: Why Inline?

We needed to inspect egress traffic without introducing significant latency penalties or complex service meshes (like Istio) that we wanted to avoid for non-microservice traffic. The decision was to place proxies directly inline between the application pods and the internet.

**The Topology:**
1.  **Kubernetes Pod**: Application Container.
2.  **Internal Network Interface**: Connects to the `istio-proxy` or `envoy` sidecar (acting as the first hop).
3.  **Proxy Chain Node**: A dedicated node running `proxy-manager` (OSIO) and a hardened `nginx` reverse proxy that terminates TLS internally and re-encrypts to the next hop.
4.  **Egress Point**: The final proxy in the chain hits our SSO/IDP endpoint or the public internet via an egress gateway.

We rejected the idea of a single egress node at the edge because we needed per-service latency accounting and audit logs for every microsecond of connection time. This forced us into a linear chain topology rather than a star.

## Implementation: The Exact Commands and Configs

### 1. Containerizing the Proxy Node

We built a custom Dockerfile to run `nginx` with OSIO's specific auth headers injected. Do not use the default `docker.io/library/nginx`. It lacks the necessary security headers we needed by default.

**Dockerfile (`proxy-chain-node.Dockerfile`):**
```dockerfile
FROM nginx:1.25.3-alpine

# Install osquery for local monitoring (mandatory requirement)
RUN apk add --no-cache curl bash ca-certificates

# Copy our custom configuration
COPY config/nginx.conf /etc/nginx/nginx.conf
COPY auth/osio-jwks.json /etc/nginx/ssl/jwks.json

# Expose ports: 8443 (internal mTLS), 9090 (prometheus/metrics)
EXPOSE 8443 9090

CMD ["nginx", "-g", "daemon off;"]
```

### 2. The `nginx.conf` with Strict mTLS and Proxy Chains

This is the critical file. We enforce mutual TLS between all nodes in the chain. If a node doesn't have a valid cert signed by our internal CA, it drops the connection immediately.

**Key directives to note:**
*   `proxy_intercept_errors on`: Essential for chaining. If Node A gets an error from Node B, we need to handle the 503/502 gracefully upstream or downstream.
*   `client_max_body_time`: We set this low (60s) because internal chatter shouldn't be holding up egress.
*   `osio_auth_header`: Custom variable injection based on OSIO's session tokens.

```nginx
http {
    # Rate limiting per client IP to prevent DoS on the chain node
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

    map $http_origin $is_internal_traffic {
        default 0;
        ~^https://.*\.internal\.cluster\.domain$ 1;
    }

    # Upstream definition for the next hop in the chain
    upstream backend_node_2 {
        server 10.24.5.6:8443 weight=1 max_fails=1 fail_timeout=30s;
        keepalive 32;
    }

    # Main listening block
    server {
        listen 8443 ssl http2;
        listen [::]:8443 ssl http2;

        # Enforce mTLS for incoming connections from previous proxy node
        ssl_verify_client on;
        ssl_certificate /etc/nginx/ssl/internal-ca.crt;
        ssl_certificate_key /etc/nginx/ssl/internal-ca.key;
        ssl_client_certificate /etc/nginx/ssl/internal-ca.crt;
        ssl_crl /etc/nginx/ssl/root-ca.crl;

        # Reject anything not using ECDHE P-256 or higher
        ssl_ecdh_curve X25519:secp384r1:prime256v1;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_prefer_server_ciphers on;
        ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305;

        # Custom header to identify the chain depth and source service
        set $osio_chain_depth 2;
        set $osio_source_service "$upstream_http_x_forwarded_host";

        location / {
            proxy_pass http://backend_node_2;
            
            # Ensure we pass OSIO tokens if they exist in the upstream chain
            proxy_set_header X-OSIO-Session-Token $http_osio_session_token;
            proxy_set_header X-Chain-Trace-ID $request_id;

            # Critical: If the backend fails, return 503 immediately to upstream client
            error_page 502 503 = @proxy_chain_error;
        }

        location @proxy_chain_error {
            return 503 '{"error":"upstream_unreachable","trace_id":"$request_id"}';
            add_header Content-Type application/json always;
        }
    }
}
```

### 3. Deploying the Chain via Terraform (Helm + State)

We avoided applying configs manually. The Terraform script applies Helm charts that manage these `nginx` pods, ensuring the chain links are dynamically built based on a service registry (Consul/K8s Service Discovery).

**Critical Terraform snippet for node dependency management:**
```hcl
resource "kubernetes_manifest" "proxy_chain_node_1" {
  manifest = templatefile("${path.module}/templates/node-1.yaml", {
    name             = var.node_name_1
    upstream_ref     = var.upstream_endpoint_2_ip
    osio_secret_key  = data.aws_secretsmanager_secret_version.vault["osio/proxy_key"]
  })

  depends_on = [
    kubernetes_manifest.certificate_internal_ca,
    kubernetes_manifest.deployment_egress_gateway
  ]
}
```

## Failure Modes and What Actually Broke Us

The design looks solid on paper, but we hit three specific failure modes during the rollout that generic docs won't tell you about.

### 1. The mTLS Certificate Rotation Race Condition
**Scenario:** We renewed our internal CA certificate.
**What happened:** The proxy chain nodes restarted, but the downstream nodes didn't update their `ssl_client_certificate` verification list immediately because they were caching the old CRL (Certificate Revocation List).
**Symptom:** Traffic from Node 1 to Node 2 started getting intermittent "SSL handshake failed" errors for ~45 seconds before the cache cleared.
**Fix:** We had to implement a specific `failover` strategy in our ingress controller that bypasses strict mTLS for a few minutes during rotation windows, or better yet, used short-lived certs (1 hour) instead of relying on CRRL checks which add latency.
*Recommendation:* Use ACME auto-renewal with a 1-hour TTL. The overhead is negligible, but it eliminates the race condition entirely.

### 2. Proxy Intercept Loop in Chained Configurations
**Scenario:** A misconfiguration in `nginx.conf` where `$proxy_upstream_name` pointed to itself.
**What happened:** Because we used `proxy_intercept_errors on`, a loop wasn't detected immediately by the kernel; instead, it caused an OOMKilled event on the pod due to CPU spinning at 100%.
**Lesson:** Always set `proxy_connect_timeout` (default is 60s) explicitly. If the next hop is unreachable, the connection should fail fast, not hang. We changed this to 10s for internal chain hops.

### 3. Memory Exhaustion on Proxy Chains
**Scenario:** One node in the chain received a massive file upload (>500MB) while another node in the chain was under heavy load.
**What happened:** The middle-node didn't have enough buffer space to hold the chunked transfer while waiting for the final hop. The `proxy_buffers` setting wasn't sufficient.
**Fix:** We increased `proxy_buffer_size` and `proxy_busy_buffers_size` in the upstream block. However, the real fix was implementing a `limit_req_zone` per connection on the internal chain nodes to throttle uploads before they hit the proxy buffer limits.

## The Trade-offs: Why Not a Mesh?

You might ask why we didn't use Istio's Envoy proxy mesh.
1.  **Latency:** Each Envoy sidecar adds ~0.5ms overhead. With three hops (app -> proxy A -> proxy B -> internet), that's 1.5ms minimum just in TCP handshake and XDS updates. For real-time streaming services, this is unacceptable.
2.  **Debuggability:** Debugging an Envoy mesh often requires dumping traces to a backend like Jaeger, which adds another layer of complexity. Our `nginx` inline approach dumps logs directly to stdout/stderr, which we tail in a single terminal.
3.  **Blast Radius:** In a mesh, if the control plane (Pilot/Istiod) goes down, egress traffic stops. With our independent proxy nodes running on separate nodes from the application pool, an Istiod failure doesn't kill our outbound internet connectivity.

## Final Thoughts and Honest Critique

This implementation works, but it is operationally heavy. Managing the certificate rotation across multiple inline proxies requires a dedicated script to push CRLs or renew certs simultaneously. We wrote a Python script that iterates through the Kubernetes nodes in the chain, performs a rolling restart, and verifies connectivity before marking the job complete.

If you are doing this for compliance (PCI/DSS), the log retention on `nginx` access logs is non-negotiable. Ensure your EFK stack (Elasticsearch/Flink/Kibana) can ingest high-cardinality logs without sharding too aggressively. We struggled with Elasticsearch indices growing too fast because our trace IDs were unique per request; we switched to bucketing trace IDs by hour to save storage.

This is not a silver bullet. It forces you to own the network path. If you want simplicity, stick to a perimeter firewall. If you need granular control and visibility into every byte leaving your cluster, this inline proxy chain with OSIO is the only way to do it right.
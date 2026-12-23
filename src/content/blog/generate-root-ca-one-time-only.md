---
title: Generate root CA (one time only)
description: 'I spent the last few weeks wrestling with Zero Trust Network Access
  (ZTNA) in a home lab environment. The goal was simple: replace a traditional perimeter
  firew...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: generate-root-ca-one-time-only
---

I spent the last few weeks wrestling with Zero Trust Network Access (ZTNA) in a home lab environment. The goal was simple: replace a traditional perimeter firewall with identity-aware access control, specifically using **spf4-proxy** to bridge Spiffe/SPIFFE trust domains with an SSO provider like Keycloak or Ory Kratos.

This is not a "set it and forget it" magic button. It requires stitching together service meshes, identity providers, and proxy daemons. Below are the exact build steps, configuration snippets I used, and the specific failure modes that will haunt you if you skip the warnings.

### The Architecture in Brief

We are running an isolated Kubernetes cluster (or a Podman/K3s setup) behind NAT.
*   **Internal Service Mesh:** Istio (or Cilium with eBPF) handling mTLS between services using SPIFFE identities.
*   **Edge Proxy:** `spf4-proxy` acting as the termination point for external traffic.
*   **Identity Provider:** Keycloak (docked into the same cluster or separate VM).
*   **Policy Engine:** Ambient Auth sidecars evaluating JWT claims against a policy definition before allowing traffic to internal SPIFFE-protected endpoints.

**Critical Limitation Upfront:** `spf4-proxy` is currently in active development. Expect breaking changes between minor versions, and assume the documentation might lag behind reality by a week or two. Do not use this for production customer data without extensive testing against the latest release notes.

### 1. Building the SPIFFE Trust Domain

Before we touch the proxy, our internal services need identities. We generate a Root CA and issue Certificates to our mesh agents.

```bash
# Generate root CA (one time only)
openssl genrsa -out spiffe-ca/root-ca.key 4096
openssl req -x509 -new -nodes -key spiffe-ca/root-ca.key \
    -days 3650 -out spiffe-ca/root-ca.pem -subj "/CN=spiffe-ca/O=home-lab"

# Prepare a namespace for mesh agents
kubectl create ns istio-system --dry-run=client -o yaml | kubectl apply -f -
```

*Note:* In my local setup, I used `envoy-filter` to inject the SPIFFE bundle into pods without deploying a full Sidecar injector everywhere, saving on resource overhead.

### 2. Configuring Keycloak as the IdP

You need a JWT that contains the `sub`, `aud`, and critically, a custom claim (let's say `azp` or `spiffe_id`) that `spf4-proxy` will validate.

Edit your Keycloak realm settings:
*   **Realm:** `home-lab`
*   **OIDC Provider:** Enabled.
*   **Token Lifespan:** Set to 5 minutes (short-lived tokens reduce blast radius).
*   **Custom Claims:** Map the user's email or a specific claim to match your policy regex.

Ensure the Redirect URI in Keycloak includes your local domain (e.g., `https://lab.home.local/auth/realms/home-lab/protocol/openid-connect/callback`). If you use DNS, this resolves fine; if you use hostnames like `localhost`, ensure your `/etc/hosts` maps it to `127.0.0.1`.

### 3. Deploying spf4-proxy

This is where most people get stuck. The binary needs to listen on a specific port and forward traffic to the mesh gateway while validating tokens against Keycloak.

I deployed it via Helm or as a static Pod. Here is the manifest snippet for the critical `config` volume:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: spf4-proxy-config
data:
  config.yaml: |
    auth:
      type: oidc
      issuer: "https://keycloak.home-lab.local/realms/home-lab"
      client_id: "spf4-proxy-client"
      client_secret_file: "/secrets/keycloak-secret"
      
      # The regex or exact string to look for in the JWT claims
      # This is the security boundary.
      claim_regex: "^[a-zA-Z0-9._-]+$" 

    network:
      port: 443
      http_route_table_type: egress
      upstream_timeout_ms: 10000
      
    policy:
      # Define which internal SPIFFE workloads are accessible
      allowlist:
        - namespace: "default"
          service: "internal-api"
          protocols: ["https"]
        
        - namespace: "frontend"
          service: "react-app"
          protocols: ["http", "h2c"]

    logging:
      level: "debug" # Start here to see exactly why a request is rejected
```

**Deployment:**
```bash
kubectl apply -f deploy/spf4-proxy.yaml
kubectl apply -f deploy/keys/k8s-secret-keycloak.yaml
```

### 4. Failure Modes and Troubleshooting (The Real Talk)

This is the section that separates a tutorial from an implementation guide. Here are the actual errors I encountered in week two.

#### Failure Mode A: Clock Skew on Local Time
**Symptom:** `503 Service Unavailable` or immediate token rejection from `spf4-proxy`.
**Cause:** Your home lab server (or K3s node) clock is drifted by more than the token validity window minus network jitter. Even if NTP is set, local kernel timers can drift during heavy loads.
**Fix:** Check system time with `date` and sync:
```bash
ntpdate pool.ntp.org  # or use chrony
# Verify skew < 10 seconds before deploying the proxy
```

#### Failure Mode B: mTLS Root CA Mismatch
**Symptom:** Internal service calls fail immediately after proxy validation passes.
**Cause:** The SPIFFE bundle distributed by Istio/Cilium uses a specific private root CA that `spf4-proxy` might not have loaded correctly if you rely on automatic certificate discovery but didn't inject the bundle file manually.
**Fix:** You must explicitly mount the SPIFFE Bundle (`.spire-bundle`) into the `spf4-proxy` container at the path defined in its config. If you missed this step, the proxy validates the user's JWT but cannot verify the downstream service's certificate chain.

#### Failure Mode C: Hostname Resolution for Upstreams
**Symptom:** Proxy successfully authenticates the user but drops connection to the internal `http://internal-api:8080`.
**Cause:** `spf4-proxy` often resolves hostnames at runtime. If your internal services use short names like `service-name.mesh.svc.cluster.local` and the proxy container doesn't have the CoreDNS config mount, resolution fails.
**Fix:** Ensure the `spf4-proxy` pod mounts `/etc/resolv.conf` and uses a service account that can reach your internal DNS (CoreDNS/Bluebox). If using Docker Compose instead of K8s, add an `extra_hosts` mapping to resolve the mesh shortnames.

#### Failure Mode D: Rate Limiting and Throttling
**Symptom:** Legitimate users get locked out intermittently.
**Cause:** By default, some OIDC providers or the proxy implementation might throttle requests per IP if they see a burst of failed authentications (which look like attacks).
**Fix:** Monitor the `spf4-proxy` metrics endpoint. Adjust the `throttle_rate` in the config if you are behind a NAT that shares an external IP among multiple devices (common in home labs).

### 5. Operational Notes and Tradeoffs

*   **Debugging:** Turn on `--v=99` or set logging level to `debug`. The logs will tell you exactly which claim failed to match the policy. However, keep this off in production.
*   **Performance:** The proxy adds ~50ms latency per hop due to JWT validation and mTLS handshake overhead. For a home lab with small payloads, this is negligible. For high-throughput APIs, consider caching identity sessions if the upstream allows it (check `spf4-proxy` docs on session affinity).
*   **Security:** This setup assumes Keycloak is secure. If an attacker compromises your home router and can MITM to your local network, they might be able to intercept unencrypted traffic from clients not strictly enforcing certificate pinning. Ensure your clients (browser or custom app) have the proxy's public cert pinned or installed in their trust store.

### Summary

Implementing ZTNA at home with `spf4-proxy` transforms your lab from a "castle-and-moat" to an identity-centric model. You gain granular control over who talks to what based on *who* they are, not just *where* they are.

However, the tradeoff is complexity and dependency risk. You now depend on three moving parts: Keycloak health, SPIFFE trust distribution, and `spf4-proxy` stability. One failure in the chain breaks access entirely.

If you decide to proceed, prioritize hardening the OIDC connection and ensuring your time synchronization is aggressive. The code is open source, but the integration patterns are still evolving rapidly. Treat this as a proof-of-concept until the project stabilizes or releases GA.
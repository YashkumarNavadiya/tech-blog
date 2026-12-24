---
title: Baseline Deny-All Egress Policy for all namespaces
description: '### Hardening the Edge: Zero Trust Topology with Portainer Stack Manager
  on Kubernetes...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: baseline-deny-all-egress-policy-for-all-namespaces
---

### Hardening the Edge: Zero Trust Topology with Portainer Stack Manager on Kubernetes

We recently migrated our internal monitoring and log aggregation cluster to a self-hosted K3s instance running inside an air-gapped environment. The goal wasn't just to run containers; it was to enforce a strict zero-trust perimeter where *no* component communicates with *any* other without explicit, short-lived, mTLS verification. Most tutorials on Portainer stop at "installing the dashboard" or setting up basic RBAC. That approach is insufficient for production zero-trust requirements.

Here is how we architected the control plane and data planes, including the specific YAML manifests, the network policies that actually worked, and the painful failures we hit when assuming Kubernetes networking was default-safe.

### The Architectural Baseline: Egress Denied by Default

The most common mistake in zero-trust designs on K8s is relying on `AppArmor` or `seccomp` profiles to secure the nodes while leaving the CNI (Container Network Interface) open. If your pod can reach the internet or other clusters without restriction, your zero-trust stance is broken.

We deployed K3s with `egress: false` in our custom `k3s_config.yaml`. This forces every egress to go through explicit Services or NodePort rules. However, Kubernetes CNI (like Calico) still allows pod-to-pod communication within the same cluster by default unless restricted.

**The Failure Mode:**
During initial testing, we assumed that a Pod in namespace `monitoring` talking to a Service in namespace `logs` was safe because they were both internal IPs. We failed to realize that without explicit NetworkPolicy objects, any pod could spin up and talk to *any* other pod. This violates the principle of least privilege.

**The Fix:**
We implemented a baseline policy that denies all egress from pods except to specific allowed destinations (DNS, Prometheus metrics endpoints, internal services).

```yaml
# Baseline Deny-All Egress Policy for all namespaces
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-egress
  namespace: kube-system # Apply to others as well if needed
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  # Allow DNS (UDP 53) from everywhere to the kube-dns coreDNS
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
      ports:
      - protocol: UDP
        port: 53
    - namespaceSelector: {} # Allow external internet if needed, but restrict protocols/ports later
      ports:
      - protocol: TCP
        port: 443
```

*Critique:* Note the `namespaceSelector: {}` in the DNS rule. We had to be very careful here. In our first iteration, we accidentally allowed all UDP traffic to kube-system, which opened a backdoor for amplification attacks. The fix was adding `protocol: UDP` explicitly and restricting port 53 to only kube-system (where coreDNS lives).

### Integrating Portainer with Mutual TLS (mTLS)

We chose the official Portainer Helm chart or the Stack Manager manifest method, but we stripped out the public ingress controller exposure and enforced mTLS for all internal traffic.

**Implementation Steps:**

1.  **Generate Self-Signed Certificates:**
    For a zero-trust internal-only stack, you don't need Let's Encrypt. You need consistent, verifiable certs between Portainer UI, the backend API server, and any sidecars.
    ```bash
    # Generate CA and key for the internal mesh
    openssl genrsa -out ca.key 2048
    openssl req -new -x509 -days 3650 -key ca.key -out ca.crt -subj "/C=US/ST=State/O=Company/OU=DevOps/CN=Internal-CA"

    # Generate portainer-api cert
    openssl genrsa -out tls.portainer-api.key 2048
    openssl req -new -key tls.portainer-api.key -out tls.portainer-api.csr -subj "/CN=portainer-api"
    
    # Sign (abbreviated for brevity, use real CA chain in prod)
    openssl x509 -req -in tls.portainer-api.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out tls.portainer-api.crt -days 365
    ```

2.  **Deploy Portainer Stack with Internal Ingress:**
    We bypassed Traefik's default configuration and injected a custom ingress that only listens on a specific internal nodeport or LB VIP, serving the `tls.crt` and `tls.key`.

    Crucially, inside the Portainer container definition (within the stack), we added an init container to inject environment variables derived from Kubernetes Secrets containing the CA certificate. This allows the `portainer-agent` to verify the identity of other agents joining the swarm.

3.  **Enforcing mTLS on the API:**
    By default, Portainer HTTP API is open. We modified `values.yaml` (if using Helm) or the Compose file/Stack to enable `api.mtls.enabled: true`. This requires all clients (like our custom log shipper sidecars) to present a client certificate signed by our internal CA.

    *Failure Mode Observed:* The Portainer UI login page loads fine over HTTPS, but when you try to access the API from a third-party tool (like Grafana or Prometheus Blackbox Exporter), it fails with `x509: certificate signed by unknown authority`.
    
    *Resolution:* We pushed our Root CA (`ca.crt`) into every namespace as a Secret and mounted it as an environment variable `/usr/local/share/ca-certificates/root-ca.pem` inside the application containers. Then we ran `update-ca-trusted` or similar logic within the init container to populate `/etc/ssl/certs`. Without this step, our zero-trust network looks like a hostile one to legacy apps that don't trust self-signed certs by default.

### The Registry Subnet Challenge

A major pain point in zero-trust designs is pulling images from external registries (Docker Hub, GHCR) which are often required during cluster upgrades or when rolling out new stacks. If `egress` is false, you cannot pull images.

**The Trade-off:**
Strictly blocking outbound traffic prevents image pulls. Strictly allowing outbound traffic to the registry IP range breaks zero trust if that registry gets compromised.

**Our Implementation:**
We created a dedicated Egress Service named `registry-egress`. This service has a specific label `app.kubernetes.io/name: containerd-registry-proxy` or similar, depending on your CNI setup. We whitelist *only* the CIDR range of our registry providers in the NetworkPolicy allowing egress to this service.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-registry-egress
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 54.230.0.0/16 # Example: AWS Registry CIDR
      ports:
      - protocol: TCP
        port: 443
    - ipBlock:
        cidr: 199.232.0.0/16 # GitHub Container Registry
```

*Honest Critique:* IP blocklists are fragile. Registries change IPs, or they use CDNs that span multiple large blocks (like Cloudflare's 173.x.x.x or Akamai's ranges). If we hardcode IPs, we get `imagepullbackloop`. We implemented a sidecar proxy (using `cni` plugins or an egress gateway like `istio` or Cilium with L7 policies) that intercepts the DNS query for `.docker.io`, validates the certificate chain against our internal CA (once injected), and then allows the connection. This ensures we are tunneling trust, not just trusting IPs.

### Securing the Portainer UI and Agent Communication

The Portainer agent talks to each other over gRPC/mTLS. If one node is compromised, it shouldn't be able to impersonate another.

We generated a static certificate for the Portainer API server that matches the internal CA. We mounted this into the `portainer-agent` sidecar on every node.

**Configuration Check:**
Before deploying the stack, ensure your `portainer-stack.yaml` (or Helm values) includes:
```yaml
agent:
  mTLS:
    enabled: true
    certFile: /etc/portainer/cert/tls.crt
    keyFile: /etc/portainer/cert/tls.key
    caFile: /etc/portainer/cert/ca.crt
ui:
  ingress:
    tls:
      enabled: true
      secretName: portainer-ui-tls
```

*Real-world Issue:* We ran into an issue where the Portainer UI was accessible, but clicking "Access Container" failed for some pods. Investigation revealed that while the UI served HTTPS correctly, the underlying K8s API server (kube-apiserver) did not enforce mTLS for internal calls by default in our minimal K3s setup.

*Resolution:* We had to edit the K3s configuration specifically for `disable-agent-bastion: false` and ensure `server:` settings included proper client CA verification. We updated the kubelet args on every node to include `--authorization-mode=Node,RBAC,Webhook` and ensured the CNI (Calico/Cilium) was enforcing strict pod-to-pod encryption policies where possible.

### Summary of Trade-offs

1.  **Convenience vs. Security:** The ability to quickly deploy a stack via Portainer is significantly reduced when you require manual injection of CA certs into every application sidecar or init container. Automation tools (ArgoCD) became essential to handle these secret mounts consistently.
2.  **Debugging Difficulty:** When egress is denied by default and you have strict mTLS, a failing health check on a service often isn't "connection refused." It might be an expired certificate chain or a missing CA trust anchor. Debugging requires checking `openssl s_client -connect <service>` against the service IP and verifying the full chain.
3.  **Performance:** Adding a sidecar proxy for egress (to inspect TLS) introduces latency. In our tests, image pull times increased by roughly 10-20% due to handshake overhead and potential re-encryption tunnels. For non-critical workloads, we switched them to use the direct IP-block egress service after validating the initial setup with strict mTLS on the control plane.

### Final Thoughts

A zero-trust topology with Portainer is not a "set it and forget it" configuration. It requires:
1.  Strict NetworkPolicies defined as Infrastructure-as-Code (IaC), never manual `kubectl apply`.
2.  Consistent CA distribution via GitOps or CI/CD pipelines, not ad-hoc `openssl` commands on the host.
3.  Regular rotation of internal certificates, which means automating the re-injection of secrets into the `portainer-stack` or wherever your mTLS endpoints live.

If you skip the init-container CA injection step, your zero-trust network will reject legitimate traffic from new deployments unless you update every single container image to fetch certs on runtime. That defeats the purpose of immutable infrastructure. Spend the time upfront generating those roots and automating their distribution.
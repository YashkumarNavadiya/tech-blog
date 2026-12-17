---
title: 'Implementing Zero Trust with Keycloak and K8s Native OIDC: Production '
description: '# Implementing Zero Trust with Keycloak and K8s Native OIDC: Production
  Notes and Pitfalls...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: implementing-zero-trust-with-keycloak-and-k8s-native-oidc-production-notes-and-pitfalls
---

# Implementing Zero Trust with Keycloak and K8s Native OIDC: Production Notes and Pitfalls

We migrated our internal cluster from the legacy `kube-proxy` iptables mode to Cilium eBPF while enforcing strict network segmentation. The access layer was handled by deploying Keycloak inside a separate namespace acting as an OIDC issuer, authenticated via Kubernetes native OIDC discovery. Below are the concrete steps, configuration snippets, and failure modes we encountered during the rollout.

## Architecture Overview

The design avoids installing a full Keycloak cluster (PostgreSQL + Redis) inside the K8s control plane or worker nodes to minimize blast radius. Instead, we run Keycloak in "standalone" mode with an external relational database managed by our RDBMS team via a `Secret` mount. We utilize `kubernetes-authenticator` logic to pass service account tokens to the Keycloak adapter.

**Network Segmentation Strategy:**
- Ingress traffic hits an Nginx Ingress Controller terminating TLS at the edge.
- The Ingress Controller proxies requests to the internal `keycloak-auth` Service (Port 8443).
- Downstream services register as OIDC clients in Keycloak.
- Service meshes (e.g., Istio/Cilium) use the JWT issued by Keycloak for mTLS verification or sidecar proxy authorization policies.

## Step 1: Provisioning Keycloak with External DB and Persistent Storage

We do not recommend running Postgres inside K8s without extreme caution on storage classes. We mount a pre-provisioned PVC containing the database dump if migrating, or rely on our central DB ops team to spin up a new instance.

**Helm Chart Customization (keycloak):**
```yaml
# values.yaml for Keycloak Helm Chart (or similar)
persistence:
  enabled: false # Do not manage DB inside K8s unless you have statefulset expertise
  existingSecret: keycloak-secret # Contains JDBC URL, username, password

postgresql: {} # Override with existing service name or empty if using standalone image without pg mount

replicaCount: 1
image:
  repository: quay.io/keycloak/keycloak
  tag: "23.0.5" # Pin version explicitly
  pullPolicy: IfNotPresent
  pullSecrets: [] # Add ECR/ACR secrets here if needed

ingress:
  enabled: true
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/clustering-issuer: letsencrypt-prod
  hosts:
    - host: auth.internal.example.com
      paths:
        - path: /
          pathType: Prefix

service:
  type: ClusterIP
  port: 8443

# Critical for OIDC flow in K8s
proxy:
  httpHeaderXForwardedProto: "https" # Ensure Keycloak thinks it's behind TLS even if internal
  httpProxy: ""
  httpsProxy: ""
  
# Enable the Kubernetes Authenticator (if needed for admin UI)
keycloak:
  extraEnvs:
    - name: KC_HOSTNAME_STRICT_HTTPS
      value: "true"
```

**Deployment Note:** We disable Keycloak's default startup wizard (`KC_BOOTSTRAP_ADMIN_USERNAME` is set in env vars via secrets to skip the web UI login). This forces headless initialization, which is faster but risks skipping critical security prompts if not scripted perfectly.

## Step 2: Configuring OIDC Clients for K8s Workloads

We need two types of clients:
1.  **Workload Identity Client:** Used by pods talking to external APIs.
2.  **Kubernetes Service Account Token Validation:** Used when Keycloak needs to validate incoming tokens from the cluster.

### The `service-account` Client Config
This client allows K8s nodes or service accounts to request tokens from Keycloak using their existing OIDC issuer (if cross-cluster) or, more commonly, we configure Keycloak to accept tokens from the *cluster's own identity provider* and then issue claims. However, the standard pattern for "K8s Native OIDC" usually implies:
*   K8s API Server issues JWTs.
*   Applications verify these JWTs against a configured issuer (`https://kubernetes.default.svc` + public key).
*   **OR** (Our case): Keycloak acts as the primary identity provider, and we use its OIDC flow for all services.

Assuming Keycloak is the Root of Trust:

1.  Log into Keycloak Admin UI (port 8080 or via admin endpoint exposed separately).
2.  Create Client `microservices-workload`.
    *   **Client ID:** `microservices-workload`
    *   **Client secret generated?** Yes (store in K8s Secret).
    *   **Bearer only:** Checked. (No frontend login needed, just service-to-service).
    *   **Standard flowEnabled:** False.
    *   **Direct Access Grants enabled:** True (for easier testing, disabled in prod).
    *   **Client Auth Method:** `client_secret_basic` for the API clients if they hold secrets, or `private_key_jwt` for mesh sidecars.
3.  Create Role Mappings: Add `roles-admin`, `roles-read-only` as standard roles for this client.

**Critical Failure Mode:** If you enable "Direct Access Grants" in production, an attacker who captures a session cookie can impersonate any user bound to that client. We disabled this immediately after initial setup and only allow token exchange via the `/realms/master/protocol/openid-connect/token` endpoint with the service account secret.

### Step 3: Integrating Keycloak as an OIDC Provider for K8s Services

We updated our `deployment.yaml` manifests to mount the environment variables required to use Keycloak for authentication. We do not inject secrets directly; we expect the cluster's credential management system (Vault/SealedSecrets) to populate them.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-service
spec:
  template:
    spec:
      containers:
      - name: app
        image: myregistry/api:1.0.4
        env:
        # OIDC Configuration
        - name: OIDC_ISSUER_URL
          value: "https://auth.internal.example.com/realms/myapp"
        - name: OIDC_CLIENT_ID
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: oidc-client-id
        - name: OIDC_CLIENT_SECRET
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: oidc-client-secret
        - name: OIDC_AUTH_URL
          value: "https://auth.internal.example.com/realms/myapp/protocol/openid-connect/auth"
        - name: OIDC_TOKEN_URL
          value: "https://auth.internal.example.com/realms/myapp/protocol/openid-connect/token"
        ports:
        - containerPort: 8080
```

**The Hard Part: Propagating Claims to Downstream Systems**
Simply authenticating the pod isn't enough; the application must extract claims (e.g., `groups`, `email`) from the ID token/JWT returned by Keycloak and enforce RBAC within the app code. If using an API Gateway or Service Mesh (Istio), we configure the PeerAuthentication resource to validate tokens against our OIDC issuer public key, ensuring that requests originating from unauthenticated sources are rejected at the L4/L7 boundary.

```yaml
# Istio Authorization Policy example leveraging Keycloak JWT
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: api-workload-policy
spec:
  selector:
    matchLabels:
      app: api-service
  action: ALLOW
  rules:
  - from:
    - source:
        requestPrincipals:
          # Allow only tokens issued by our Keycloak realm
        - "api://[a-z0-9.-]+.internal.example.com"
      requestHeaders: [authorization]
```

## Step 4: Handling Service Account Tokens and K8s Integration

If you are implementing "Kubernetes Native OIDC," you might be leveraging the `kubernetes` cluster role or creating a specific token exchange mechanism where a pod requests an access token from Keycloak using its own client secret.

**Reproducible Secret Creation:**
We avoid hardcoding secrets in YAML files. We use `kubectl create secret`:

```bash
kubectl create secret generic app-secrets \
  --from-file=oidc-client-id=myapp-workload \
  --from-file=oidc-client-secret=<base64-encoded-or-rotated> \
  --dry-run=client -o yaml | kubectl apply -f -
```

**Failure Mode: Token Expiration and Rotation**
Keycloak issues short-lived access tokens by default (e.g., 5 minutes). If your application logic caches these tokens aggressively, you will face rapid failures. Our retry policy uses exponential backoff but includes a check for `expired_token` status codes. The application must refresh the token using the `refresh_token` grant if one is present in the initial JWT response, or re-authenticate via the client secret.

## Critique of Design Choices and Tradeoffs

**1. Single Point of Failure: Keycloak Instance**
Running a single replica of Keycloak (even with stateful storage) introduces risk. While we use an external DB, the application server itself is a bottleneck.
*   *Mitigation:* We implemented aggressive horizontal scaling limits for requests but kept the instance count at 1 to preserve session state integrity easily (Keycloak's distributed session store requires Redis). Moving to a Redis-backed Keycloak cluster would increase complexity significantly without solving the underlying need for strong session coherence across nodes.
*   *Alternative:* Use an OIDC provider like Auth0 or AWS Cognito if scaling beyond 5 concurrent users becomes a constraint, but then you lose fine-grained control over client scopes and custom claims.

**2. Network Latency in OIDC Flows**
Every time a user (or untrusted service) hits the API for the first time, it triggers an HTTP request to `auth.internal.example.com`. In our latency-sensitive trading floor environment, this 50-100ms roundtrip is unacceptable.
*   *Solution:* We implemented token introspection caching at the gateway level. If a JWT is valid and not yet expired, we validate locally against a short-lived copy of the public key or rely on the signature verification if the key rotation policy is strict enough (Keycloak supports periodic JWKS updates).

**3. Secret Management Drift**
We discovered that storing `oidc-client-secret` in K8s Secrets managed by ArgoCD leads to constant reconciliation loops if not handled with a specific ignore file or sync strategy. We switched to SealedSecrets for the client secrets, ensuring they are applied as immutable CRDs rather than standard Kubernetes Secrets which get mutated during upgrades.

**4. The "Bearer Only" Trap**
Setting `Bearer only` on Keycloak clients is common but dangerous if the client secret isn't rotated frequently. An attacker stealing a client secret can replay requests indefinitely until rotation. We enforce a strict 24-hour rotation schedule for non-production environments and utilize automatic rotation tools (like Vault Auth Method) in production to inject new secrets into K8s Secrets without downtime.

## Final Thoughts on Production Readiness

This architecture satisfies the requirement of Zero Trust by validating every request against an external identity provider rather than trusting IP ranges or basic auth tokens. However, success depends entirely on the security of the Keycloak instance itself.

Ensure you have:
1.  **Hardened TLS:** Use Let's Encrypt with HTTP-01 challenges only if your internal network allows it; otherwise, use certificate authorities that support OCSP stapling properly.
2.  **Audit Logging:** Configure Keycloak to send audit logs to your SIEM (Splunk/ELK) via a sidecar or file mount, not just the console.
3.  **Database Isolation:** Keep the Postgres database on a different network plane than the K8s worker nodes if possible, preventing lateral movement in case of container escape.

The complexity lies not in the installation commands, but in managing the lifecycle of the OIDC clients, rotating secrets without restarting pods, and ensuring the upstream identity provider (if cross-cloud) doesn't invalidate tokens unexpectedly. Monitor your Keycloak `kc-server.log` closely for any "Access Denied" spikes that might indicate token skew issues between the API gateway and the IDP.
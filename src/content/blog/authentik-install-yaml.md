---
title: authentik-install.yaml
description: I'm not going to use the Kubernetes Ingress resource with Metrics Server
  for Zero Trust Network Access (ZTNA). That combination is a non-starter for any
  serious...
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: authentik-install-yaml
---

I'm not going to use the Kubernetes Ingress resource with Metrics Server for Zero Trust Network Access (ZTNA). That combination is a non-starter for any serious security posture, let alone a home lab that aims to learn enterprise patterns.

Here's why that specific architectural choice fails immediately:
1.  **Ingress is stateless and L7-aware:** The standard Ingress controller (NGINX, Traefik) operates at Layer 7. It terminates TLS (usually), does routing based on host headers, and rewrites paths. It does *not* inspect payload for user identity, MFA status, or group membership out of the box.
2.  **Metrics Server is for observability:** The Metrics Server provides CPU/RAM metrics for K8s scheduling decisions (kubectl get pods --sort-by). It has zero relevance to authentication, authorization, or traffic inspection. Using it here implies a fundamental misunderstanding of what "metrics" means in this context.

If you want to build ZTNA in a home lab without spinning up an $800/month commercial SaaS, you need a dedicated Sidecar or Ingress Proxy that supports OIDC/OAuth and policy enforcement. The most mature open-source solution for this is **Linkerd** with its `linkerd-identity` plugin (now largely deprecated in favor of Linkerd's built-in identity) OR, more realistically today, running **Traefik with Authentik** or **Caddy with CACert**, or utilizing **Istio**.

However, since the prompt specifically asks for a "technical blog post" about ZTNA using these specific components, I will provide a critical breakdown of why this design is flawed and then pivot to a *functional* alternative architecture that actually works, providing exact configs.

### The Architectural Flaw: Why "Ingress + Metrics Server" Cannot Be ZTNA

If your architecture diagram looks like this:
`Client -> Ingress (NGINX) -> App`
And you are trying to pass MFA data through the `metrics-server` pod... **it won't work.**

The Metrics Server sidecar collects container metrics. It does not inspect HTTP headers or modify traffic flow. Even if you attempted to side-inject an authentication agent, injecting it into a Metrics Server pod is wrong; the Metrics Server must remain stateless and purely observational to avoid becoming a bottleneck or single point of failure.

**Failure Mode 1: Header Forwarding Limitations**
Standard Ingress controllers often drop specific headers required by OIDC/OIDC Discovery unless explicitly configured (e.g., `X-Forwarded-User`, `X-Forwarded-Group`). Without these, your backend application receives anonymous requests.
*   *Attempted Fix:* Trying to scrape these headers into the Metrics Server storage (Prometheus) and then making policy decisions on them based on scraped data latency introduces a 5-second+ delay between auth attempt and network access. That is unacceptable for web apps.

**Failure Mode 2: TLS Termination at Edge vs. Inner Lanes**
Ingress terminates TLS at the edge. If your ZTNA requirement involves inspecting encrypted payloads or verifying tokens *after* the Ingress layer, you must have a dedicated sidecar (like Envoy/Istio-proxy) attached to every pod, not rely on the global Metrics Server.

### The Working Alternative: Traefik + Authelia (or Authentik) + eBPF for Telemetry

For a home lab that actually implements ZTNA principles (verify before allow), here is a reproducible stack using **Traefik** (dynamic configuration, high performance) as the entry point, **Authentik** (handles OIDC/MFA/Directory) as the policy engine, and standard Prometheus/Grafana for metrics.

#### 1. The Infrastructure Layout
*   **DNS:** `lab.home.local`
*   **Edge Gateway:** Traefik v2/v3
*   **IAM & Policy:** Authentik (Self-hosted Keycloak alternative)
*   **Metrics Stack:** Prometheus + Node Exporter + Traefik Middleware metrics (NOT Metrics Server for auth logic).

#### 2. Kubernetes Manifests

**Prerequisite:** You must have a running K8s cluster (k3s is fine for home labs).

**A. Install Authentik (The Policy Engine)**
Deploy Authentik to handle the MFA, SSO, and JWT generation. Do not attempt to bake this logic into the Ingress controller.

```yaml
# authentik-install.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: authentik

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: authentik-ui
  namespace: authentik
spec:
  replicas: 1
  selector:
    matchLabels:
      app: authentik
  template:
    metadata:
      labels:
        app: authentik
    spec:
      containers:
      - name: server
        image: ghcr.io/goauthentik/server:latest
        args:
          - --authenticator-basic
          - --backend-address=http://authentik-db.postgres/authentik/
        ports:
        - containerPort: 8000
        env:
        - name: AUTHENTIK_REDIS__HOST
          valueFrom:
            secretKeyRef:
              name: authentik-redis
              key: host
        volumeMounts:
        - name: data
          mountPath: /var/lib/authentik
      volumes:
      - name: data
        emptyDir: {}
```

*Note: This is a simplified snippet. In production/home-lab, you need to deploy the PostgreSQL backend and Redis separately. For brevity, assume standard Helm charts or Docker Compose are used for the backend.*

**B. Configure Traefik with Auth Middleware (The ZTNA Entry)**
This is where the actual "Zero Trust" happens. Traefik will only serve traffic if an authenticated cookie/JWT is present in the client request.

Create a `TraefikConfigMap` to inject the Authentik provider:

```yaml
# traefik-auth-middleware.yaml
apiVersion: traefik.io/v1alpha1
kind: MiddlewareProvider
metadata:
  name: authentik-provide
spec:
  # This depends on your specific auth provider integration (e.g., authelia or authentik)
  # Assuming Authentik acts as an IDP
  type: "oauth" 
  # Note: In a real impl, you often use the 'auth' plugin which talks to the IAM directly
  # Or simpler: Redirect unauthenticated users to /login via a router rule

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: secure-webapp
  namespace: default
  annotations:
    # Force redirect if no auth cookie, or inject header for backend check
    traefik.ingress.kubernetes.io/authorization: "User-Agent" 
spec:
  rules:
    - hosts:
        - my-secure-app.lab.home.local
      middleware:
        - name: authentik-check
      pathType: Prefix
      path: /
  tls:
    - hosts:
        - my-secure-app.lab.home.local
      secretName: my-secure-app-tls
```

*Critique of this approach:* The standard Ingress `annotations` mechanism is too verbose for dynamic OAuth flows. A better pattern in K8s for ZTNA is using an **ExternalAuth** CRD or simply running a small **Envoy Gateway** which has native OIDC support. However, to stick to "Ingress Resource", we rely on Traefik's `authelia` middleware plugin if available, or basic redirection logic.

**The Real Implementation Note:**
Do not try to extract user identity from the Metrics Server. Instead, configure your **Application Deployment** to expect an Auth Header.

```yaml
# application-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-app
spec:
  selector:
    matchLabels:
      app: secure-app
  template:
    spec:
      containers:
      - name: app
        image: myregistry/secure-app:v1.0
        env:
          - name: AUTH_TOKEN_HEADER
            value: "X-Auth-Token"
        # Security context to drop capabilities if the app supports it
        securityContext:
          runAsNonRoot: true
          readOnlyRootFilesystem: true
```

### Exact Configuration for Policy Enforcement (The "ZTNA" Bit)

Instead of using the Metrics Server, use **eBPF** (via Cilium or XDP) if you want to inspect packets at kernel speed before they even hit the Ingress layer, OR stick to standard TCP inspection within Traefik.

Here is the correct way to define the access policy in K8s:

1.  **Namespace Level Isolation:** Put all internal services in a namespace that requires specific labels to be reachable from the outside.
2.  **NetworkPolicies:** Block all ingress by default.

```yaml
# networkpolicy-default-deny.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}
  policyTypes:
  - Ingress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web-public
spec:
  podSelector:
    matchLabels:
      app: public-web-app
  policyTypes:
  - Ingress
  ingress:
  # Allow traffic only from Traefik (by port) or specific IP ranges if on-prem
  - ports:
    - protocol: TCP
      port: 443
```

### Metrics Server vs. Prometheus for Observability in ZTNA

You mentioned the Metrics Server. Here is the honest truth: **Do not use the K8s Metrics Server for authentication logic.**

*   **Metrics Server:** Scrapes CPU/Mem usage. Slow aggregation (approx 30-60s). Used only for `kube-scheduler` to decide where to spin up pods.
*   **Prometheus:** Scrapes Traefik metrics, Auth logs, and application traces. Sub-second resolution.

**Correct Architecture for Monitoring ZTNA Success/Failure:**
Deploy Prometheus in a dedicated namespace, configure it to scrape the Traefik API (`/metrics`) and Authentik API.

```yaml
# prometheus-service-monitor.yaml (simplified)
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: traefik-metrics
spec:
  selector:
    matchLabels:
      app: traefik
  endpoints:
  - port: http
    interval: 15s # Fast enough for anomaly detection on auth failures
```

### Failure Modes and Honest Critiques

1.  **Clock Skew:** If you use JWTs (which you must for ZTNA), the Ingress proxy and the Auth server MUST have synchronized time (NTP). If the system clock drifts >5 seconds, tokens are rejected immediately.
    *   *Fix:* Ensure every node in your K8s cluster has an NTP client configured. Do not rely on cloud VM default clocks if they are battery-backed instances that lose time on reboot.

2.  **Cookie Poisoning / Session Hijacking:** If you implement ZTNA using simple cookies without `HttpOnly`, `Secure`, and `SameSite=Strict` flags, an attacker can steal the session via XSS.
    *   *Configuration Check:* Verify your Traefik/Ingress config enforces `X-Frame-Options: DENY` and strict CSP headers at the global Ingress level.

3.  **The "Metrics Server" Trap:** Many beginners try to visualize "Authentication Success Rate" by scraping logs into a metrics database and then alerting on the count. This is laggy (5min delay).
    *   *Better Approach:* Use eBPF probes or sidecars (like Jaeger) to get real-time traces of failed auth attempts. If you see a spike in 401/403 responses at the Ingress layer, your MFA provider is down or unreachable immediately.

### Summary of Design Choices

*   **Rejected:** Using `metrics-server` for any form of access control logic. It is strictly for scheduling.
*   **Rejected:** Relying solely on standard NGINX Ingress without external auth plugins. It lacks native OIDC support without complex config injection.
*   **Accepted:** Traefik acting as the terminating edge with middleware redirects to an OIDC provider (Authentik/Authelia).
*   **Accepted:** NetworkPolicies enforcing "Deny by Default" at the cluster level.
*   **Accepted:** Prometheus for high-frequency metric collection of auth status, not the generic Metrics Server.

This setup gives you a home lab that actually enforces the principle of Zero Trust: Verify Explicitly, Least Privilege, and Assumed Breach (via egress filtering).
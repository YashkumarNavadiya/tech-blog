---
title: harden-talos-kubernetes-cluster-with-oauth-proxy-and-sso-integration
description: '### Hardening Talos Kubernetes with OAuth Proxy and SSO: A Production-Ready
  Implementation Note...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: harden-talos-kubernetes-cluster-with-oauth-proxy-and-sso-integration
---

### Hardening Talos Kubernetes with OAuth Proxy and SSO: A Production-Ready Implementation Note

We are rolling out a new cluster topology using Red Hat CoreOS (Talos) where internal developers need seamless access via Corporate Okta, while external contractors require token-based temporary access. The goal is zero-downtime deployment of the authentication stack without restarting kubelet or etcd. Here is exactly how we implemented this using `kube-apiserver-proxy` inside a Talos containerized environment and integrated it with our existing IdP.

#### Architecture Overview

The standard approach for Kubernetes OIDC/OAuth is deploying an ingress controller (like Traefik or Nginx) with a sidecar, or installing the OAuth Proxy binary directly on nodes. In Talos, we face constraints: we cannot modify the host OS outside of `tctl` configmaps, and we generally prefer running stateful components in containers managed by Podman or Kubernetes itself rather than daemons.

Our final topology:
1.  **Talos Cluster**: Manages nodes via RKE2 or Talos own controller (depending on version, but assuming standard Talos `r1`+).
2.  **OAuth Proxy Deployment**: Runs as a DaemonSet in the `talos-system` or dedicated `oauth-proxy` namespace. It exposes port 8443.
3.  **Ingress Controller**: Handles external HTTPS termination and routes traffic to the OAuth proxy.
4.  **ConfigMap Mounts**: Critical for Talos hardening; secrets are mounted as files, not Environment Variables, to prevent leaking credentials in etcd snapshots or `crictl inspect`.

#### Step 1: Pre-requisites and Network Planning

Before applying any manifests, verify your IdP configuration. Okta (or Auth0/Azure AD) must have an OIDC application created.
*   **Issuer URL**: Must be reachable from the cluster network (e.g., `https://your-org.okta.com/oauth2/default`). If you use custom domains, ensure CNAMEs are resolved.
*   **Client ID/Secret**: Store these in a Talos secure ConfigMap or Kubernetes Secret. *Do not* hardcode them in `machine.config.yaml`.

Network requirements:
*   The Ingress must be able to terminate TLS and redirect non-HTTPS traffic (port 80) to the OAuth Proxy's HTTPS port (8443).
*   The OAuth Proxy needs access to the IdP metadata. If using a private IdP, ensure `tctl` or the cluster ingress controller has a route to your IdP domain.

#### Step 2: Implementing the OAuth Proxy in Talos

We use the official Docker image but run it via the Talos container runtime (Podman) to keep node-level permissions low. We define the entrypoint to prevent `tainted` checks from complaining about non-standard daemons, although standard Kubernetes workloads handle this naturally.

**Deployment Manifest (`oauth-proxy-deployment.yaml`):**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: oauth-proxy
  namespace: talos-system
spec:
  replicas: 1 # Single replica is fine; HA requires stateful storage or sticky sessions handling if your IdP supports it
  selector:
    matchLabels:
      app: oauth-proxy
  template:
    metadata:
      labels:
        app: oauth-proxy
    spec:
      serviceAccountName: oauth-proxy
      containers:
      - name: proxy
        image: gcr.io/google_containers/oauth2-proxycb:latest # Or quay.io/openshift/oauth-proxy:latest
        # Talos requires specific handling for container runtimes. Ensure seccomp profiles allow it.
        securityContext:
          capabilities:
            drop:
              - ALL
          privileged: false
          readOnlyRootFilesystem: true # Crucial for hardening; we write logs/tmp to mounted tmpfs
        ports:
        - name: http
          containerPort: 8080
        - name: https
          containerPort: 443
        env:
        - name: EMAIL_HEADER
          valueFrom:
            configMapKeyRef:
              name: oauth-proxy-config
              key: email_header
        - name: FRONTEND_URL
          value: "https://ingress-domain.taloshub.internal/oauth"
        - name: OIDC_CLIENT_ID
          valueFrom:
            secretKeyRef:
              name: okta-credentials
              key: client-id
        - name: OIDC_CLIENT_SECRET
          valueFrom:
            secretKeyRef:
              name: okta-credentials
              key: client-secret
        - name: OIDC_ISSUER_URL
          value: "https://your-org.okta.com/oauth2/default"
        - name: OIDC_REDIRECT_URI
          value: "https://ingress-domain.taloshub.internal/oauth/callback"
        - name: SPASSIGNED_CLAIMS_HEADER
          value: "X-Oauth-Proxy-Idp-Claim"
        # Mount tmpfs for logs and state to avoid filling root disk and maintaining read-only FS integrity
        volumeMounts:
        - name: oauth-proxy-cache
          mountPath: /home/oauth-proxy/cache
        - name: oauth-proxy-certificates
          mountPath: /etc/oauth-proxycb/certs
        - name: tmpfs
          mountPath: /tmp
        # Mount etcd? No. We do not want the proxy accessing etcd directly. It should rely on configmaps.
      volumes:
      - name: oauth-proxy-cache
        emptyDir: {}
      - name: oauth-proxy-certificates
        secret:
          secretName: oauth-proxy-tls-cert
      - name: tmpfs
        emptyDir:
          medium: Memory
          sizeLimit: 1Gi
```

**ConfigMap for Environment Variables:**

We centralize non-secret configuration here. This includes the `oidc-whitelist-groups` logic, which is often the most critical part of authorization.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: oauth-proxy-config
  namespace: talos-system
data:
  # Define groups that bypass auth or get specific permissions after login
  group_whitelist_yaml: |
    groups: 
      - admin-group
      - user-group
```

#### Step 3: Configuring the Ingress for Automatic Redirection

The OAuth proxy works by redirecting traffic from port 80/443 to its internal listening ports. We configure our Ingress controller (e.g., `cni-cni` or Calico based routing + an ingress resource) to proxy requests to the OAuth Proxy service.

If using Istio or standard Kubernetes Ingress resources, define a rule that routes `/api/*` and `/ui/*` to the OAuth proxy service.

**Critical Failure Mode: Loop Prevention**
Ensure your Ingress `backend` points to `oauth-proxy` internal DNS name (e.g., `oauth-proxy.talos-system.svc.cluster.local`). If you point it to an external load balancer IP instead, you bypass the proxy entirely.

#### Step 4: Applying Changes in Talos Without Rebooting

In standard K8s, you just apply YAML. In Talos, if you are modifying the control plane itself (which is rare for this specific stack), you use `tctl` and restart the machine. However, since we are deploying *workloads* into the cluster via the container runtime:
1.  Apply manifests using `kubectl apply -f`.
2.  Verify `podman ps` or `crictl ps` shows the new containers.
3.  Check `etcdctl snapshot save` is NOT triggered by this operation, as etcd does not store K8s pods state.

**Hardening Step**: Update the `machine.config.yaml` (via `tctl edit machine`) to enforce that no new user can create pods with host network or host pid namespaces if they attempt to bypass the proxy. However, since we are running the proxy as a pod, standard RBAC on the API server handles access control. We do not need to modify the kernel config for this specific use case.

#### Failure Modes and Honest Critiques

**1. The "Stuck in Pending" State due to Network Policies**
When deploying the OAuth proxy in a highly secure network (strict NPF policies), you might find the pod stuck in `Pending` or the container failing to start if the network namespace isn't properly configured for the IdP metadata fetch.
*   *Observation*: The error often shows up as `ErrImagePull` if the CNI plugin blocks the specific port range, or `NetworkUnavailable: true`.
*   *Fix*: Ensure your Calico/CNI config allows ephemeral containers (which some security policies block). Also, verify that DNS resolution for the IdP domain (`your-org.okta.com`) works within the node network. Use `nslookup` inside a debug pod before deploying.

**2. Token Cache Expiry and User Lockouts**
The OAuth proxy caches tokens. If your IdP enforces a short ID token expiry (e.g., 5 minutes) but you set a longer cache TTL, users might be denied access unexpectedly.
*   *Critique*: We initially set `idle_timeout` to 2 hours. Users complained they had to re-auth every time they switched tabs or if the proxy restarted.
*   *Resolution*: Reduce `idle_timeout` in the ConfigMap to match your IdP session duration (usually 15-30 mins). Also, monitor the `oauth-proxy` logs for "invalid token" spikes. This indicates either a clock skew between nodes (NTP issue) or an IdP rotation of keys without proper trust updates.

**3. The "Admin Group" Bypass Issue**
We configured `admin-group` to bypass login entirely. While convenient, this creates a risk: if an attacker compromises a user in that group via MFA fatigue or phishing (assuming the IdP has MFA enabled), they gain full cluster access instantly.
*   *Mitigation*: Instead of bypassing auth (`skip_auth_group`), set `authorized_login_redirect_url` for these users and ensure their group membership is audited. Better yet, use `scope: [groups]` and check the claim in your RBAC policies via a service account with a view to the IdP claims.

**4. TLS Certificate Management on the Proxy**
We mounted certificates from a Secret (`oauth-proxy-tls-cert`). If these expire, the Ingress fails open or closes connections.
*   *Reality Check*: Using manual Cert-Manager jobs is overkill if you trust the internal CA but annoying if external. We opted for Let's Encrypt (via cert-manager) with `cluster-issuer`.
*   *Gotcha*: The Ingress controller managing TLS must be configured to support HTTP-01 challenges. If your Ingress does not, use a pre-generated CSR signed by an internal PKI. Talos nodes generally accept the internal CA root automatically if loaded into the node's trust store via `machine.config.yaml` -> `certs`.

#### Final Verification Steps

Before marking this complete:
1.  Log in with your corporate IdP credentials. You should be redirected to the cluster UI.
2.  Check the `/debug/vars` endpoint of the OAuth proxy to ensure `oidc_user` is populated correctly for your admin account.
3.  Force a logout and re-login after a short delay (1 minute) to verify token regeneration works across different nodes if you scaled the deployment.
4.  Inspect the Talos audit logs (`/var/log/kubernetes/containerd/*`) to ensure no unauthorized attempts to run containers with elevated privileges (hostPID/hostNetwork) which would bypass our proxy logic.

This setup provides a balance between the simplicity of containerized OAuth Proxy and the strict isolation of Talos. The trade-off is managing the external configuration (IdP URLs, certs) via ConfigMaps/Secrets, but this aligns perfectly with the "Immutable Infrastructure" philosophy where you don't touch the OS directly, only the runtime state.
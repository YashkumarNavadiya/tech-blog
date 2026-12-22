---
title: 'Implementing mTLS for Upstream CDN and SaaS Integrations: A Post-Morte'
description: '# Implementing mTLS for Upstream CDN and SaaS Integrations: A Post-Mortem
  of Our Zero Trust Push...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: implementing-mtls-for-upstream-cdn-and-saas-integrations-a-post-mortem-of-our-zero-trust-push
---

# Implementing mTLS for Upstream CDN and SaaS Integrations: A Post-Mortem of Our Zero Trust Push

We recently migrated our public-facing API traffic through Cloudflare Enterprise to enforce mutual TLS (mTLS) on upstream connections. The goal was explicit: terminate external connections at the egress edge using our own root CA-validated certificates, ensuring that no data leaves our network without cryptographic proof of the peer's identity.

This note documents the implementation strategy, the specific tools used (Helm charts and `cert-manager`), exact configuration snippets, and the hard lessons learned during the transition from HTTP to mTLS on high-volume egress paths.

## The Architecture Decision

We decided not to require mTLS for every single downstream SaaS provider in our portfolio. That would have introduced an unmanageable certificate renewal burden (let's say `cert-manager` cronjobs running at scale) and blocked integrations with legacy vendors who don't support client cert auth.

Instead, we adopted a "Zero Trust by Default" model for critical upstream egress:
1.  **Inbound:** All inbound traffic to our endpoints requires mTLS.
2.  **Outbound (SaaS):** Standard HTTP is allowed only to whitelisted domains with verified certificates (via automated CAA/CAA-busting workarounds if necessary, or strict allowlists).
3.  **Outbound (Upstream CDN/Caching):** We terminated connections from our edge nodes to a secondary CDN tier using mTLS, treating the CDN as an untrusted network segment despite its SLA guarantees.

## Implementation: The Tooling Stack

We moved away from raw `nginx` configs for this requirement and opted for the Traefik Helm chart combined with `cert-manager`. Why?
*   **Cert Management:** Automatic rotation is non-negotiable for mTLS. If a cert expires on an upstream connection, the entire pipeline breaks silently or loudly depending on timeout settings.
*   **Traffic Shaping:** Traefik's dynamic config reloading handles certificate switching much faster than static `nginx` reloads during peak load.

### Step 1: Root CA Setup and Issuance

We use a private root CA (generated via OpenSSL or HashiCorp Vault PKI) that signs all downstream client certificates. We do *not* rely on public CAs for egress authentication because we need to validate the identity of our specific SaaS integrations, not just verify they have a valid cert chain.

```bash
# Generate Private Root CA (Example using OpenSSL)
openssl genrsa -out ca.key 4096
openssl req -new -x509 -days 3650 -key ca.key -out ca.crt \
    -subj "/C=US/O=InternalCorp/CN=InternalRootCA"

# Create a CSR for the Upstream Client (e.g., our API Gateway talking to Vendor X)
openssl genrsa -out client-api-key.pem 2048
openssl req -new -key client-api-key.pem \
    -subj "/CN=api-gateway.internal.corp/O=InternalCorp" \
    -out client-api.csr

# Sign the CSR with the Root CA
openssl x509 -req -days 365 -in client-api.csr \
    -CA ca.crt -CAkey ca.key -CAcreateserial \
    -out client-api.crt -extfile <(echo "extendedKeyUsage=clientAuth")
```

In production, we automate this signing step inside our CI/CD pipeline (GitHub Actions or GitLab CI) that injects these keys into the Kubernetes Secret before deploying the pod.

### Step 2: Configuring the Egress Gateway

The critical piece is the `serversTransport` block in our Ingress definition. This tells the load balancer to present the client certificate we just generated when connecting to the backend service or upstream CDN.

#### The Traefik Ingress Resource
Save this as `egress-ingress.yaml`:

```yaml
apiVersion: traefik.containo.us/v1alpha1
kind: ServerTransport
metadata:
  name: api-gateway-mtls-config
spec:
  # Enable TLS and set the cert to present
  clientAuthType: RequestHeaderAndCert
  trustedCACerts:
    - path: /etc/traefik/cert/ca.crt
      format: pem
  
  certificates:
    - certFile: /etc/traefik/tls/client-api.crt
      keyFile: /etc/traefik/tls/client-api-key.pem
      # Critical: Force the client to use this identity
      domain: "*.vendor-x.io" 
```

#### The Ingress Rule
Connect the above to a standard Ingress resource:

```yaml
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRouteTCP
metadata:
  name: upstream-cdn-egress
  namespace: networking
spec:
  entryPoints:
    - websecure-internal
  routes:
    - match: Host(`cdn-edge.internal.corp`) && Port(`443`)
      services:
        - name: vendor-x-api
          port: 8080
  tls:
    # We are NOT using cert-manager here for the server cert if we want strict mTLS.
    # However, for public-facing egress, you MUST still have a valid server cert.
    certResolver: letsencrypt-prod 
```

Wait—there is a nuance here. For **internal** egress (where we control both ends), we might skip server-side TLS and rely purely on the client certificate if latency is the primary concern. But for **external** SaaS integrations (e.g., sending logs to Datadog, billing to Stripe), we generally *must* present a valid server cert while requiring a valid client cert from them if they support it.

If the SaaS provider does not support mTLS (the vast majority of public APIs), we face a dilemma:
1.  **Terminate mTLS at our edge:** The traffic becomes unencrypted between us and the vendor once we hit their non-mTLS endpoint. We accept this risk because the alternative (blocking the connection) breaks business logic.
2.  **Use an intermediate proxy:** We spin up a VM or k8s pod *inside* our network with mTLS enabled, forward traffic to the SaaS over mTLS (if they support it), or use HTTP/2 ALPN negotiation tricks if they accept custom CAs.

**Our chosen path for non-mTLS-friendly vendors:**
We terminate mTLS at our Egress Gateway using a public certificate issued by DigiCert via `cert-manager`. We do not attempt to handshake with the vendor's server using our private CA, as their TLS stack will reject it immediately. This is the only viable implementation for 90% of SaaS integrations today. The "Zero Trust" comes from strict network segmentation (VPC peering, PrivateLink) rather than just mTLS.

**Correction:** True Zero Trust mTLS requires the remote end to validate our client cert. If we are pushing data *to* a SaaS that doesn't speak mTLS, we cannot enforce mTLS in the traditional sense. We must treat those connections as "insecure" but isolated via VPC/Network Policies.

### Updated Strategy: Handling Non-mTLS Vendors

After deploying the above and hitting 50 errors immediately with Stripe and SendGrid (because they don't send a CertificateRequest), we pivoted.

**The Hybrid Model:**
1.  **Strict mTLS:** Enabled only for internal services, partner APIs that support client certs, or our own downstream CDNs.
2.  **Network Isolation + Public Certs:** For public SaaS vendors, we disable the `clientAuth` requirement in Traefik for specific IngressRoutes and rely on Network Policies (Kubernetes) to restrict which pods can initiate egress traffic.

#### Example: Switching a Route back to Public Certs
If mTLS fails against a target, we revert the `serversTransport` config dynamically or via HPA rollback, presenting only a public leaf cert.

```yaml
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRouteTCP
metadata:
  name: stripe-ingress (Relaxed)
spec:
  entryPoints:
    - websecure-external
  routes:
    - match: Host(`stripe.com`) && Port(`443`)
      services:
        - name: stripe-proxy
          port: 8080
          # No clientAuth defined here, defaulting to anonymous or peer-check-only via CA bundle if needed
  tls:
    certResolver: letsencrypt-prod 
```

### Step 3: Handling Upstream CDN Integration

We integrated with a secondary edge provider (e.g., Fastly) using mTLS. Their documentation provided the exact PEM block we need to configure in our ingress layer.

**Fastly Integration Config Example:**
They require us to present a client certificate during handshake if we are accessing their internal cache nodes via IP rather than domain names.

1.  Obtain the Fastly Client Certificate from the portal (PEM format).
2.  Mount it into the pod:
    ```yaml
    volumes:
      - name: fastly-cert
        hostPath:
          path: /mnt/fastly-certs/client.crt
          type: File
      - name: fastly-key
        hostPath:
          path: /mnt/fastly-certs/client.key
          type: File
    volumeMounts:
      - name: fastly-cert
        mountPath: /etc/traefik/certs/fastly-client.crt
      - name: fastly-key
        mountPath: /etc/traefik/certs/fastly-client.key
    ```

3.  Update the Ingress to use this specific certificate for a hostname rule like `fastly-cache.internal.corp`.

## Failure Modes and Debugging

During the initial rollout, we encountered three critical failure modes that generic guides often miss:

### 1. The "Expired Root" Trap
We signed our client certs with a private CA but forgot to rotate the root key every year. When the root expired, all downstream connections dropped instantly because the server couldn't verify the trust chain up to the root.
*   **Symptom:** `SSL_CTX_use_PrivateKey_file` errors in logs, connection refused despite correct IP/port.
*   **Fix:** Automated rotation of the Root CA is mandatory. We set a cron job in our CI/CD pipeline to sign a new root cert 1 month before expiration and update the `ca.crt` volume mounted on all ingress pods.

### 2. SNI Mismatch with mTLS
Some upstream CDNs reject connections if the Server Name Indication (SNI) doesn't match the certificate in use, even if client auth is enabled. When we switched to mTLS for a specific domain, some CDN nodes refused the handshake because they expected the SNI of their public domain, not our internal hostname.
*   **Symptom:** `SSL_ERROR_RX_RECORD_TOO_LONG` or immediate TCP RST.
*   **Fix:** Ensure the SNI matches the target public hostname exactly, regardless of the client certificate being presented. The client cert is checked after the TLS handshake initiation (SNI).

### 3. Certificate Pinning Failures on Mobile Clients
When we enforced mTLS for a mobile SDK integration, users started seeing "Your connection is not private" warnings because our internal CA wasn't pre-loaded in their OS trust store (Android/iOS do this strictly only for enterprise certificates installed by policy).
*   **Mitigation:** We stopped forcing mTLS for public-facing mobile apps and reverted to standard HTTPS with strict HSTS, relying on device management profiles to install our custom root CA instead of expecting the client to validate a peer's cert against a private root.

## Final Thoughts on Tradeoffs

The implementation of full mTLS for all upstream integrations is operationally expensive. The overhead of managing PKI (certificate requests, revocation lists, rotation schedules) outweighs the marginal security gain for connections where you cannot verify the remote party's identity anyway.

Our final architecture:
*   **Internal/East-West Traffic:** Strict mTLS with private CAs.
*   **North-South to SaaS:** Standard TLS (public CA) + Network Policies (Kubernetes `NetworkPolicies` denying all egress except specific CIDR ranges).
*   **CDN Upgrades:** mTLS where supported, falling back to SNI-based routing with public certs otherwise.

The "Zero Trust" in this context is achieved through a combination of cryptographic identity verification where possible and rigorous network segmentation where it isn't, rather than a magical "one-click mTLS everywhere" button that breaks integrations with the global internet.
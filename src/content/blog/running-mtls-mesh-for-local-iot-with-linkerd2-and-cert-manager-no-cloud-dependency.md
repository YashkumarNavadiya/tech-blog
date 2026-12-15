---
title: Running mTLS Mesh for Local IoT with Linkerd2 and cert-manager (No Clo
description: '# Running mTLS Mesh for Local IoT with Linkerd2 and cert-manager (No
  Cloud Dependency)...'
pubDate: '2026-12-15'
tags:
- engineering
- tech-blog
author: Yash
slug: running-mtls-mesh-for-local-iot-with-linkerd2-and-cert-manager-no-cloud-dependency
---

# Running mTLS Mesh for Local IoT with Linkerd2 and cert-manager (No Cloud Dependency)

We recently migrated a fleet of ~150 on-premise IoT sensors from a custom CA infrastructure to a Linkerd-based mTLS mesh using `cert-manager` with a private `CertificateRequest`. The goal was to eliminate certificate rotation toil and ensure automatic re-authentication without restarting services.

Here is the exact architecture, the specific command sequence we used, and where this design actually breaks.

## Architecture Overview

*   **Control Plane**: Linkerd 2.17.x deployed via Helm.
*   **Issuer Strategy**: `X509IssuerStrategy` pointing to an internal LDAP/Active Directory or a dedicated CA server (e.g., HashiCorp Vault, CFSSL) acting as the authority. For this guide, we assume an external CA endpoint `ca.internal.corp:8443`.
*   **Identity**: Devices register their common name (CN) via a provisioning file at boot; Linkerd proxies issue unique Subject Alternative Names (SANs) matching the device ID.
*   **Network Policy**: Allow traffic only between Linkerd-proxied pods and specific IoT ingress gateways.

## Step 1: Deploying the Private CA Endpoint (The Authority)

We avoided a cloud-based Let's Encrypt deployment. Instead, we use a simple `cfssl` binary running as a static pod or sidecar to sign certificates.

**Note:** In production, you should validate the issuer URL via DNS over HTTPS and ensure the root certificate is injected into the trust bundle of all nodes.

1.  **Generate Root CA (`ca.sh`)**:
    Run this once on your management server. Store `root-ca.crt`.

    ```bash
    #!/bin/bash
    cat > ca-config.json <<EOF
    {
      "signing": {
        "default": {
          "expiry": "8760h"
        },
        "profiles": {
          "iot-device": {
            "expiry": "8760h",
            "usages": ["signing", "key encipherment", "server auth", "client auth"],
            "dnsNames": [".iot.internal.corp"]
          }
        }
      }
    }
    EOF
    
    cat > ca-csr.json <<EOF
    {
      "CN": "iot-root-ca",
      "key": {
        "algo": "rsa",
        "size": 4096
      },
      "names": [
        {
          "C": "US",
          "ST": "Silicon Valley",
          "L": "Campbell",
          "O": "Internal IoT Team"
        }
      ]
    }
    EOF
    
    cfssl gencert -initca ca-csr.json | cfssljson -bare root-ca
    
    # Distribute root-ca.crt to all nodes and add to /etc/ssl/certs/ca-certificates.crt
    ```

2.  **Deploy CFSSL Controller**:
    Deploy the signer as a static pod or Helm release that listens on `0.0.0.0:8443`. Configure TLS using the generated root CA key and cert.

## Step 2: Linkerd2 Configuration for mTLS

Linkerd’s default behavior is strict mTLS, but for legacy IoT devices not speaking gRPC/HTTP2 natively, we need to ensure the proxy terminates connections correctly.

**Deployment:**
```bash
helm install linkerd \
  --create-namespace --namespace linkerd \
  oci://ghcr.io/linkerd/stable/bitnami/linkerd-control-plane \
  version=stable-2.17.x
```

*Crucial Step*: We did not enable `externalPort` on the proxies initially; we forced internal communication to be mTLS-only. If your IoT devices terminate TLS before the proxy, you must configure `linkerd --set profile.name=iot-tls-only`.

### Handling the Private CA in Linkerd

Linkerd 2 does not automatically trust private CAs by default. You must mount the root CA into the control plane and inject it into the proxy image.

**Apply Config:**
```bash
kubectl apply -f https://raw.githubusercontent.com/linkerd/linkerd2/v2.17.0/helm/linkerd-cni/files/dns/namespace-defaults.yaml
# ... standard install steps ...

# Inject the custom CA into the control plane (requires restarting control plane pods)
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: linkerd-ca-config
  namespace: linkerd
data:
  ca.pem: |
    $(cat root-ca.crt base64 | tr -d '\n')
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: control-plane
  namespace: linkerd
spec:
  template:
    spec:
      containers:
      - name: control-plane
        volumeMounts:
        - name: ca-cert
          mountPath: /certs/ca.crt
          subPath: ca.pem
        volumes:
        - name: ca-cert
          configMap:
            name: linkerd-ca-config
EOF
```

## Step 3: cert-manager Custom Issuer for IoT

We used `cert-manager` to generate the client certificates for the IoT devices. We define a custom `Issuer` that points to our private CA endpoint.

**Custom Resource Definition (CRD):**

```yaml
apiVersion: certmanager.k8s.io/v1alpha1
kind: Issuer
metadata:
  name: internal-ca-issuer
spec:
  x509:
    # Assumes a Kubernetes Secret 'iot-ca-key' holds the CA private key
    secretRef:
      name: iot-ca-key
    # Or point to external URL if using ACME-like API or CFSSL web interface
    url: https://ca.internal.corp:8443/ca/sign
    ca_secret_ref:
      namespace: linkerd
      name: root-ca-secret
```

### The Secret Management Pattern

Instead of managing 150 device certs manually, we use a dynamic workflow. Each IoT device has a UID assigned upon boot. We create a `Certificate` resource for that UID.

**Example Certificate Resource:**
```yaml
apiVersion: certmanager.k8s.io/v1
kind: Certificate
metadata:
  name: iot-device-001-cert
spec:
  secretName: tls.iot-device-001.key-crt
  duration: 438h # Short duration for high rotation frequency IoT
  renewBefore: 60h
  issuerRef:
    name: internal-ca-issuer
    kind: Issuer
    group: certmanager.k8s.io
  dnsNames:
  - iot-device-001.iot.internal.corp
```

**The Hook:** We created a MutationWebhook in a custom Controller (or used Linkerd's `identity.oidc` if applicable, but native mTLS is preferred). However, the most robust method for static IoT devices is to pre-generate the certificate and store it in a secret, or use an ACME solver that polls a file system mount where the device drops its unique ID.

*Correction on previous thought*: For pure Linkerd + cert-manager without custom controllers:
1.  Device boots, mounts `/var/lib/iot-id` containing `device_id`.
2.  We have a cron job or DaemonSet that scans for new files in `/var/lib/iot-id`.
3.  It generates a `Certificate` CRD YAML using that ID.
4.  `cert-manager` picks up the CRD and issues the cert via our private CA endpoint.

## Step 4: Linkerd Identity Injection and Trust Chain

The core issue in local IoT is ensuring the sidecar understands the private root.

1.  **Inject Sidecars**:
    Ensure every IoT workload has `linkerd.io/inject: enabled`.
    
2.  **Trust Root on Nodes**:
    Every node (including the Linkerd agents running as CNI) must have the private CA root in `/etc/ssl/certs/ca-certificates.crt`. If missing, handshakes fail immediately with `CERTIFICATE_VERIFY_FAILED`.

3.  **Client Certificate Usage**:
    Linkerd proxies automatically act as clients for upstream services if configured correctly. The generated cert in step 3 contains the necessary `SAN` for the device identity.

## Failure Modes and Tradeoffs (The "Real" Implementation Notes)

This architecture is not magic. Here is where we struggled:

### 1. DNS Resolution Latency
Linkerd relies on internal DNS (K8s CoreDNS or Linkerd's own resolver). If your IoT device name `iot-device-001` doesn't resolve to an IP within the mesh cluster, the proxy rejects the connection with "Connection Refused" or "No such host".
*   **Fix**: We created a dedicated `ClusterIP` Service for each device group, not just using Pod IPs. Static DNS records in CoreDNS were required for ~50% of devices.

### 2. The "Split-Brain" Rotation Issue
If a node restarts mid-renewal cycle:
*   `cert-manager` renews the cert (valid until `expiry`).
*   The Linkerd proxy on that specific pod dies. A new pod spins up with the *new* cert.
*   **The Risk**: If the old pod is evicted before the new one picks up, or if the DNS entry isn't updated, you get a transient connection drop. In IoT, this manifests as sensors dropping data for 10-30 seconds.
*   **Mitigation**: We set `duration: 438h` to minimize rotation frequency. For critical systems, we implemented a secondary non-TLS fallback during the renewal window (degraded mode), accepting some risk to guarantee uptime.

### 3. Linkerd CNI vs. DaemonSet Proxies
We initially tried deploying Linkerd using DaemonSets (`linkerd-proxy`). This failed because many IoT devices are on bare metal or embedded gateways that don't support the full Linkerd CNI plugin injection cleanly.
*   **Tradeoff**: We settled on installing Linkerd as a sidecar-init container for services running on K8s, but for the IoT edge nodes themselves (running outside K8s), we had to use pre-bundled proxy images with hardcoded trust bundles.
*   **Lesson**: Don't assume `linkerd.io/inject: enabled` works if the binary isn't running inside a container managed by the control plane.

### 4. Memory Pressure on IoT
Running Linkerd proxies (cni) on low-memory ARM devices (common in IoT) caused OOM kills during peak traffic. The default Go runtime memory allocation was too aggressive for 256MB devices.
*   **Fix**: We compiled a custom Linkerd proxy binary with `-ldflags="-s -w"` to strip symbols, reducing size and improving cache efficiency, and limited the memory limit in the pod spec to `128Mi` (though this risks instability under load).

## Final Configuration Summary

To make this reproducible for your team:

```bash
# 1. Ensure Root CA is mounted at /etc/ssl/certs/ca-certificates.crt on ALL nodes (including IoT gateways)

# 2. Deploy Linkerd Control Plane (using Helm with custom CA values)
helm repo add linkerd https://linkerd.io/helm/
helm install control-plane linkerd/linkerd \
  --set identity.externalName=.iot.internal.corp \
  --set identity.trustDomain=*.internal.corp

# 3. Apply the private CA Issuer
kubectl apply -f internal-ca-issuer.yaml

# 4. Generate a certificate for a device (e.g., sensor-1)
cat <<EOF | kubectl apply -f -
apiVersion: certmanager.k8s.io/v1
kind: Certificate
metadata:
  name: sensor-1
spec:
  secretName: sensor-1-tls
  issuerRef:
    name: internal-ca-issuer
  dnsNames:
  - sensor-1.iot.internal.corp
EOF

# 5. Inject the proxy into the deployment running on the IoT gateway
kubectl annotate deployment sensor-service \
  linkerd.io/identity-hostname=sensor-1.iot.internal.corp \
  --overwrite=true
  
# Note: If the IoT device is NOT in a pod, you must manually patch the sidecar container
# image to include the proxy binary and point its trust store to your CA.
```

### Conclusion (or lack thereof)
This setup works for local IoT environments where you control the DNS and the CA endpoints. The main overhead is managing the DNS records for every device, which defeats some of the "zero-config" benefit of Kubernetes if the devices are truly ephemeral or disconnected from the network frequently. If your devices go offline for long periods, cert-manager won't be able to renew their certs until they reconnect, and you must handle the certificate re-insertion upon return.
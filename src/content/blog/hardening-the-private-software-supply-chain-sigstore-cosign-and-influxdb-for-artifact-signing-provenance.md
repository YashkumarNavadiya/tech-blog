---
title: 'Hardening the Private Software Supply Chain: Sigstore, Cosign, and Inf'
description: '# Hardening the Private Software Supply Chain: Sigstore, Cosign, and
  InfluxDB for Artifact Signing & Provenance...'
pubDate: '2026-12-13'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-the-private-software-supply-chain-sigstore-cosign-and-influxdb-for-artifact-signing-provenance
---

# Hardening the Private Software Supply Chain: Sigstore, Cosign, and InfluxDB for Artifact Signing & Provenance

We recently migrated our internal microservices architecture from a standard GitHub-hosted workflow to a fully self-hosted private supply chain. The goal was twofold: maintain strict compliance with internal security policies (no public keys for production artifacts) and introduce immutable audit logging of the signing events themselves.

The resulting stack uses **Cosign** for cryptographic verification, **Sigstore Fulcio** (self-hosted) for identity binding, and **InfluxDB** to store signing metadata as high-cardinality time-series data.

Here is the implementation breakdown, including specific configuration details, trade-offs we encountered, and how we handled failures in production.

## Architecture Overview

The core workflow involves:
1.  **CI Pipeline**: Builds the image, pushes it to our private container registry (Harbor/ECR), then signs it using Cosign connected to our local Fulcio instance.
2.  **Verification**: Deployment pods verify signatures against Cosign before pulling images.
3.  **Logging**: The signing event (including identity hash, image digest, signature creation time, and verification status) is shipped via `cosign`'s `--insecure-allow-http` (for testing) or standard HTTPS endpoints to an InfluxDB write API.

> **Note**: We do not store private keys in the environment. Fulcio handles PKI signing. Our custom layer connects Fulcio's JWT issuance to InfluxDB.

## Step 1: Self-Hosting Sigstore Components (Fulcio & Rekor)

We deployed Sigstore components using Helm on our Kubernetes cluster. This avoids managing separate VMs for signature generation.

### Deployment Script Snippet
We use the official Sigstore helm chart but disable the public cloud endpoints to force local issuance.

```bash
helm repo add sigstore https://charts.sigstore.dev
helm install sigstore sigstore/cosign \
  --set fulfillment.enabled=true \
  --set rekor.inject.token=true \
  -n sigstore

# Customizing Fulcio to sign with our internal OIDC provider (Dex/Kube-Oidc)
# We mount the Fulcotool container and pass in the OIDC issuer and JWKS endpoint.
```

**Critical Trade-off**: Running Fulcio locally means you must manage the rotation of Fulcio's root KMS keys yourself. The default Sigstore setup uses cloud KMS; disabling it shifts operational burden to your team. We set up a cron job via Prometheus operator alerts to trigger re-key generation monthly.

## Step 2: Configuring Cosign for Private Signing and InfluxDB Logging

Standard `cosign` CLI commands output to stdout or push signatures directly to the registry. To integrate with our custom logging stack, we modified the CI pipeline (GitHub Actions/GitLab CI/ArgoCD) to execute a sidecar script that captures the signing response and sends it to InfluxDB.

### The Signing Workflow
We utilize `cosign bundle` or direct attestation upload. Here is the exact command pattern we use in our GitHub Actions runner:

```bash
# 1. Build and Push
docker build -t "${IMG_NAME}:${TAG}" .
docker push "${IMG_NAME}:${TAG}"

# 2. Sign the image
# We use Fulcio's public endpoint (configured for our private cloud) via --upload-to-rekor if needed,
# but here we sign directly with Fulcio via OIDC.
cosign sign-blob --yes \
  --oidc-issuer https://${INTERNAL_OIDC_ISSUER} \
  --oidc-client-id ${OIDC_CLIENT_ID} \
  --oidc-secret-file /var/run/secrets/kubernetes.io/serviceaccount/token \
  "${IMG_NAME}:${TAG}"@sha256:${IMAGE_DIGEST}

# 3. Capture logs and ship to InfluxDB
# We grep the signature event (which contains the subject identity) and pipe to our log aggregator.
cosign sign-blob --yes "${IMG_NAME}:${TAG}"@\{sha256\} > /dev/null 2>&1 | \
  grep -oP '(?<="sub":\K[^"]+)' | \
  while read ID; do
    curl -X POST 'https://<INFLUXDB-URL>/api/v2/write' \
      --header "Authorization: Token $TOKEN" \
      --data-urlencode "db=supply_chain" \
      --data-urlencode "retentionPolicy=default" \
      --data-urlencode "precision=nano" \
      --data-urlencode 'lines=["time,"event_type","subject_id","image_digest","verification_status"]' \
      --data-urlencode 'values=["'"$(date +%s%N)"',"sign","'$ID'",'$IMAGE_DIGEST',"success"]]"'
  done
```

**Implementation Detail**: The `--oidc-secret-file` path above is a Docker-in-Docker pitfall. In our actual setup, we pass the OIDC secret via Kubernetes Secret volume mounts to avoid exposing it in environment variables, which can get logged in standard output streams.

### The InfluxDB Schema
We don't need complex queries; we just need high write throughput with efficient downsampling later. Our measurement `signing_events` has the following tags and fields:

*   **Tags**: `subject_id` (Subject's OIDC claim), `cluster_node`, `service_name`, `verification_status`.
*   **Fields**: `image_digest` (string), `sig_hash` (string), `timestamp` (long).

**Why InfluxDB over Elasticsearch?**
While ES is great for full-text search, our use case is strictly time-series audit logs. InfluxDB handles the cardinality of thousands of unique image digests and identities more efficiently for downsampling queries (e.g., "Show me all signing failures in Region US-East last hour"). We run Flux queries to alert if `verification_status` == 'error' > 3 times in 10 minutes.

## Step 3: Verification at Runtime (The Deployment Gate)

The most critical part of a secure supply chain is preventing unverified images from ever hitting production.

### Kubernetes Admission Controller or Image Policy Webhook
We deployed a `confidential-computing` or `image-policy-webhook` sidecar. However, for simplicity and speed, we utilized an Istio External Authorization policy combined with Cosign's verification API.

**Policy Configuration (Istio/EnvoyFilter)**:
```yaml
apiVersion: security.istio.io/v1beta1
kind: RequestAuthentication
metadata:
  name: cosign-verification-policy
spec:
  selector:
    matchLabels:
      app: api-gateway
  jwtRules:
  - issuers:
    - "https://fulcio.sigstore.svc.cluster.local"
    jwksUri: "https://fulcio.sigstore.svc.cluster.local/.well-known/jwks.json"
```

**The Verification Logic**:
We do not trust the registry signature alone. We verify the image against the Rekor transparency log and ensure the signer was our internal OIDC issuer.

```bash
# This is the standard cosign verification command run during deployment readiness checks
cosign verify-gpg \
  --certificate-key-path /etc/cosign/pubkey.pem \
  --signature-policy https://policy.example.com/signing.policy.rego \
  ${IMAGE}@${DIGEST}
```

**Wait, we use Cosign's remote verification?**
In our production cluster, we mounted the Fulcio public key (generated by Fulcio during startup) into every pod. The verification is local to the node to avoid external network dependency for the decision logic, though the *logging* of the signature event is asynchronous via InfluxDB API calls.

## Failure Modes and Honest Critiques

During the initial rollout, we hit three specific issues that generic tutorials ignore.

### 1. Rekor Log Synchronization Latency
We initially saw cases where Cosign signed an image but Rekor (the transparency log) hadn't logged the attestation yet when the admission controller checked.
*   **Symptom**: Deployment pods crashloop with "image signature verification failed".
*   **Root Cause**: High write throughput on our local Rekor instance caused occasional disk I/O latency, making the "latest" hash available in the log slightly delayed.
*   **Fix**: We switched from writing to a single Rekor backend to a distributed setup or increased the retention buffer. More practically, we updated our verification logic to retry fetching the attestation twice with a 5-second backoff before failing the pod pull.

### 2. InfluxDB Cardinality Explosion
We initially created a field for `image_tag` (e.g., `v1.2.3-hotfix-1`). This blew up cardinality in the database, causing query slowness and memory pressure on InfluxDB.
*   **Lesson**: Never store mutable tags like version numbers or git commit hashes as series keys. Use them only if they map to a unique immutable ID (like `subject_id` or `image_digest`).
*   **Correction**: We normalized all versioning to the `image_digest` field and removed `version` from tags entirely.

### 3. Fulcio OIDC Token Expiry
We ran into issues where the CI pipeline failed to sign because the OIDC token used to authenticate the signer expired mid-pipeline run.
*   **Symptom**: Cosign command fails with `401 Unauthorized` or missing subject claims.
*   **Mitigation**: We configured a sidecar proxy (Traefik/Envoy) in front of the Fulcio endpoint with short-lived internal certs, but more importantly, we implemented a retry loop in the CI script specifically for OIDC token refresh logic if the response indicates `401`.

## Trade-offs Summary

*   **Pros**: Complete isolation from public keys; auditable trail of exactly who signed what image and when (stored immutably in InfluxDB/Rekor); compliance ready.
*   **Cons**: Operational complexity is high. You are now responsible for managing the Fulcio PKI lifecycle, Rekor log rotation, and the integrity of your internal OIDC provider. If your internal CA expires or rotates incorrectly, your supply chain halts until you rotate keys across all clusters simultaneously.

## Reproducibility Checklist

If you want to replicate this in your own environment:
1.  Deploy Sigstore Helm charts with `fulcio.enabled=true`.
2.  Configure your OIDC provider (Dex/Keycloak) and issue a public key set for Fulcio.
3.  Set up InfluxDB (preferably using the `telegraf` agent to stream logs from CI runners rather than direct HTTP calls in scripts, which are flaky).
4.  Implement retry logic in your verification step; do not fail immediately on transient Rekor/InfluxDB network hiccups.

This stack is robust for medium-to-large clusters but requires dedicated SRE attention to key management. For small teams, the cost of managing Fulcio might outweigh the benefits unless you have strict regulatory requirements demanding on-prem signature issuance.
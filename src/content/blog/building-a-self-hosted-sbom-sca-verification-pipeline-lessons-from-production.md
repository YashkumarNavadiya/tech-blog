---
title: 'Building a Self-Hosted SBOM & SCA Verification Pipeline: Lessons from '
description: '# Building a Self-Hosted SBOM & SCA Verification Pipeline: Lessons from
  Production...'
pubDate: '2026-12-18'
tags:
- engineering
- tech-blog
author: Yash
slug: building-a-self-hosted-sbom-sca-verification-pipeline-lessons-from-production
---

# Building a Self-Hosted SBOM & SCA Verification Pipeline: Lessons from Production

We recently migrated our internal build systems off of a fully managed CI runner to an on-prem air-gapped environment due to compliance requirements. The immediate headache wasn't just the lack of internet access; it was the inability to trust any pre-packaged artifact that hadn't been inspected by us. We needed a pipeline that generates Software Bill of Materials (SBOM), performs Static Application Security Testing (SAST/SCA) on source and artifacts, signs binaries, and creates an unbroken chain of custody.

Here is how we architected it using Go, Cosign, Syft, and Sigstore in a self-hosted model, including the specific commands we ran and where the implementation went wrong.

### Architecture Overview

The pipeline runs on Kubernetes inside our private network. It does not rely on GitHub Actions or Azure DevOps for the CI logic itself; we built a custom runner using our existing job orchestration framework.

**Core Components:**
1.  **Source Control:** Internal GitLab (self-hosted). Webhook pushes trigger the pipeline.
2.  **Build Agent:** A hardened Docker-in-Docker (DinD) setup running the actual compilation.
3.  **Security Layer:**
    *   `syft`: For SBOM generation (CycloneDX/SPDX format).
    *   `cosign`: For signing artifacts and verifying signatures against our private Fulcio instance.
    *   ` rekor` (Sigstore): For immutable public-key infrastructure log storage.
4.  **Registry:** Private Harbor instance for storing images and container blobs.

### Step-by-Step Implementation Notes

#### 1. Enforcing SBOM Generation at Build Time

We refused to scan post-build. The SBOM must be generated during the build stage so it is immutable relative to that specific build output.

**The Problem:** Developers using local Go modules or npm often have stale locks.
**The Fix:** We modified the Makefile logic in our internal template repo to force a clean `go mod tidy` and `npm ci` before any compilation.

*Commands used inside the Docker build context:*

```bash
# Inside the builder container (rootless docker or podman preferred for security)
RUN --mount=type=cache,target=/root/.cache/go-build \
    go mod download && \
    go mod tidy && \
    # Generate SBOM before building
    syft ./bin/release > release.cdx.xml \
    && cosign sign-blob --yes release.cdx.xml
```

**Tradeoff:** Generating an SBOM adds ~2-5 seconds to the build time. For large monorepos, this can be noticeable. We opted for caching the dependency resolution but re-scanning every build to ensure the material matches the binary hash exactly. If a developer modifies `go.sum` mid-build without a commit, the pipeline fails immediately.

#### 2. Signing Artifacts with Sigstore (Cosign)

We cannot push unverified images to our Harbor registry. Every image tag pushed must have a corresponding signature stored in our internal Rekor instance.

**Configuration:** We set up a local Fulcio instance to issue X509 certificates to our CI service account. This avoids public key exposure while maintaining cryptographic verification capabilities.

*Config snippet for `cosign` client within the pipeline job:*

```yaml
# cosign-signer configmap example
apiVersion: v1
kind: ConfigMap
metadata:
  name: cosign-kms-config
data:
  # Pointing to our internal Key Management System (Vault/HSM)
  kubecm-fulcio-url: "https://fulco.internal.company.com"
  rekor-url: "https://rekor.internal.company.com"
```

**The Command:**
When pushing to Harbor, we execute:

```bash
cosign sign -y --oidc-provider=google --role-bindings-file=oidc-claims.yaml \
  --key env://K8S_AUTHORIZATION_CODE cosign.sigstore.dev.myorg.io \
  myregistry.internal/org/app:v1.2.3-build-1234
```

**Failure Mode:** If the developer's SSH key or OIDC token is rotated without a script update, the pipeline halts with a `certificate verification failed` error. We had to implement a cron job that checks certificate expiration on our signer nodes 3 days before expiry and triggers an automatic rotation script in Vault. Don't rely on manual rotation; automation is mandatory here.

#### 3. Artifact Attestation and Verification

Generating the SBOM isn't enough. We must prove *who* signed it and that the signature hasn't been tampered with after generation.

We implemented a "Verify then Sign" pattern for critical production releases, although our main pipeline skips verification to save time (verification happens in the promotion stage).

**Verification Logic:**
Before marking a build as `ready`, we run:

```bash
cosign verify-blob --certificate-identity-regexp="^oci://myregistry.*$" \
    --certificate-oidc-issuer="https://fulco.internal.company.com" \
    myregistry.internal/org/app:v1.2.3-build-1234 > /dev/null || exit 1
```

If this returns non-zero, the build is marked as `failed` in our internal status board.

### Critical Failure Modes and "Gotchas"

#### The Syft Size Bloat Issue
Early in development, we noticed `syft` was consuming excessive disk space due to its internal SQLite cache storing all scanned packages. In our high-volume environment (500+ builds/day), the `/tmp/syft` directory hit inode limits within 4 hours of operation.

**Solution:** We wrote a wrapper script that clears the syft cache *after* extraction if the artifact was already downloaded, or rotates it to a separate volume:
```bash
# Only clear if we successfully extracted the SBOM JSON
if [ -f "$SBOM_PATH" ]; then
    rm -rf /tmp/syft-cache/*
fi
```

#### The "Localhost" Dependency Hell
Our initial pipeline attempted to pull security tools directly from Docker Hub (`ghcr.io/greenfieldlabs/syft`). Since we were air-gapped, this failed immediately. We mirrored the entire `greenfieldlabs`, `anchore`, and `sigstore` catalogs to our local registry using `docker push` from a build machine that had temporary internet access (via a break-glass tunnel).

**Command to mirror:**
```bash
# Mirroring a base image and its specific tool version
docker run --rm \
  -v $LOCAL_REGISTRY:/output \
  -v /var/run/docker.sock:/var/run/docker.sock \
  docker.io/library/alpine:latest \
  sh -c "apk add curl && \
  curl -sL https://ghcr.io/v2/{owner}/{repo}/manifests/{tag} | gunzip > /output/manifest.json"
```
*Note:* The above is a conceptual simplification. Realistically, we used `skopeo` to sync layers:
```bash
skopeo --insecure-policy copy docker://ghcr.io/greenfieldlabs/syft:0.84.0 \
  docker://myregistry.internal/library/syft:0.84.0
```

#### Rekor Log Storage Capacity
Storing signatures in Rekor is essential for non-repudiation, but the immutable log grows infinitely. We set up a log rotation policy where old entries are archived to cold storage (S3 or local tape) every 24 hours, keeping only the last 7 days in the hot path. However, this breaks historical verification for builds older than 7 days unless we explicitly copy entries to an archive endpoint before rotation. **We missed this on launch**, causing developers to be unable to verify legacy images for the first month until we retroactively archived the logs.

### Final Thoughts on Design Choices

We chose a monolithic Kubernetes deployment for our runners instead of ephemeral agents because spin-up time on bare metal was too variable with our network policies. The downside is complexity in managing secrets across nodes. We solved this by using `sealed-secrets` rotated daily via our internal Vault API.

Another critique: We prioritized SBOM generation over deep SAST for the initial release, relying on upstream vulnerability databases (like NVD) fed into Syft. While faster, this means we miss out-of-band CVEs not yet in their database. We are now integrating a local mirror of GitHub's Security Advisories database to feed Syft directly, reducing reliance on external network calls.

The biggest lesson: **Trust is an operational state, not a property of code.** If your signing keys drift, or if your registry goes offline, your chain is broken. Automate the repair, automate the rotation, and assume you will need to re-sign everything at least twice a year.
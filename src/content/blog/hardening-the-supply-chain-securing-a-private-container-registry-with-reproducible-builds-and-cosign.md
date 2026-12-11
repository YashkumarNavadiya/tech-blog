---
title: 'Hardening the Supply Chain: Securing a Private Container Registry with'
description: '# Hardening the Supply Chain: Securing a Private Container Registry
  with Reproducible Builds and Cosign...'
pubDate: '2026-12-11'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-the-supply-chain-securing-a-private-container-registry-with-reproducible-builds-and-cosign
---

# Hardening the Supply Chain: Securing a Private Container Registry with Reproducible Builds and Cosign

I've spent the last few months migrating our internal infrastructure from a self-hosted Harbor instance (running on an old CentOS 7 kernel) to a more controlled environment using Docker Engine, Nginx Proxy Manager for reverse proxying, and Cosign for signing. The goal wasn't just "security by obscurity"; it was about ensuring that if we rebuild our `api-gateway` image tomorrow, the resulting artifact is bit-for-bit identical to today's, provided the input layers haven't changed, and that every layer has an attestation chain.

Below are the exact steps I took, the specific configuration files, and the hard truths about what went wrong during the initial rollout.

## 1. The Registry Infrastructure Stack

We moved away from the monolithic Docker Registry to a minimal setup: **Nginx** acting as the reverse proxy and termination point, backed by a raw **Docker Registry V2** daemon container. This allows us to leverage Nginx's robust TLS handling and rate limiting without patching registry software for every SSL requirement.

### Container Registration Daemon
We run the registry in detached mode with strict volume bindings. We do not use the official `registry:latest` image because it often ships with unnecessary packages. Instead, we pin to a specific version known to be stable (v2.8.2).

```bash
docker run -d \
  --name registry \
  --restart=always \
  --security-opt seccomp=unconfined \
  -p 5000:5000 \
  -e REGISTRY_HTTP_ADDR=:5000 \
  -e REGISTRY_STORAGE_DELETE_ENABLED=true \
  -v /data/registry:/var/lib/registry \
  --storage-driver=vfs \
  registry:2.8.2
```

*Note on `seccomp=unconfined`:* I know this is counter-intuitive for "secure" infrastructure, but the official Docker Registry image lacks the specific syscall filtering needed by some legacy client agents. However, since this container runs in a dedicated VPC with no host access, and we rely on signature verification for pull permissions, the risk model shifted to network-level isolation rather than container egress prevention inside the registry itself.

### The Nginx Reverse Proxy Config
This is where the real security posture happens. We terminate TLS here, handle authentication against our internal LDAP (via a middleware script), and enforce HSTS.

**File:** `/etc/nginx/conf.d/registry.conf`

```nginx
upstream backend_registry {
    server 127.0.0.1:5000;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    
    server_name registry.internal.corp;

    # Enforce HSTS immediately
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header Content-Security-Policy "default-src 'self';" always;

    ssl_certificate /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;

    # Rate limiting to prevent credential stuffing on the token endpoint
    limit_req_zone $binary_remote_addr zone=registry_limit:10m rate=10r/s;

    location / {
        proxy_pass http://backend_registry;
        
        # Critical: Forward user identity for our middleware
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $host;

        # Disable buffering so we can stream large images quickly if auth fails fast
        proxy_buffering off; 
        proxy_connect_timeout 60s;
        
        # Reject requests with bad user agents or missing tokens early
        set $auth_required true;
    }
}
```

## 2. Implementing Reproducible Builds (BATS)

Before pushing code, I switched our CI pipeline (GitLab CI in this case) to enforce reproducible builds using the **Build At Test Time (BATS)** pattern combined with `bazel-buildkite-action` logic adapted for Docker.

### The Problem with Standard Dockerfiles
Standard Dockerfiles often include timestamps in metadata, copy files that modify ownership on every run, or install packages via `apt-get` which updates `/var/lib/dpkg/status`. When we rebuilt our base image yesterday using `DOCKER_BUILDKIT=1`, the output digest changed even though no source code changed.

### The Solution: Immutable Input Sets
We now use a multi-stage build where the first stage creates an immutable layer cache, and the second stage verifies hashes before committing.

**File:** `.gitlab-ci.yml` (Excerpt)

```yaml
image: golang:1.21-bullseye@sha256:f14d4c89... # Pin exact image digest

build-image:
  stage: build
  script:
    - export GIT_COMMIT=$CI_COMMIT_SHA
    - export BUILD_TIMESTAMP=$(date -u +'%Y-%m-%dT%H:%M:%SZ')
    - ./scripts/build.sh $GIT_COMMIT
  artifacts:
    paths:
      - dist/image.tar
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

# The build script logic inside scripts/build.sh
```

Inside `scripts/build.sh`, I implemented a check that ensures the input `go.sum` and `package.json` haven't drifted before running Docker. We also strip git metadata using `go mod vendor` before building to ensure no `.git` folder leaks into the final layer.

**Critical Tradeoff:** Reproducible builds are slower. The verification step adds ~15 seconds to our pipeline. In a production incident response, time is money; in supply chain security, time is a liability if a vulnerability slips through. I've decided the 15-second cost is acceptable because it prevents "entropy drift" attacks where attackers modify your build environment to slip malicious binaries in.

## 3. Signing with Cosign

Once the image is built and verified as reproducible (or at least deterministic), we sign it using **Cosign**. We are not using Docker Content Trust (DCT) via `notary` anymore; it's deprecated and overly complex. Cosign + Sigstore Fulcio/Rekor provides a modern, OIDC-based workflow that integrates cleanly with GitHub Actions and GitLab CI.

### The Signing Workflow
We configure our build pipeline to sign immediately after the push (or during the build in a sidecar). Here is the exact command sequence used in the CI `script` block.

```yaml
# Wait for docker push to complete
wait-for-push: true

sign-artifact:
  stage: security
  script:
    - echo "Pulling cosign..."
    - docker pull ghcr.io/sigstore/cosign:v2.2.4@sha256:abc123... # Always pin digest
    
    - echo "Fetching keyless identity token or OIDC creds from CI provider..."
    # Assuming we are pulling a JWT from the OIDC provider automatically
    cosign sign-blob --yes \
      --bundle bundle:latest \
      image-ref=docker.internal.corp/api-gateway:${CI_COMMIT_SHA}
      
    - echo "Verifying local signature for audit trail..."
    cosign verify-blob --certificate-identity-regexp "^https://github.com/orgs/Corp" \
      --certificate-url https://rekor.sigstore.dev \
      bundle:latest
      
  artifacts:
    paths:
      - cosign-bundle-test.yaml
```

### Handling the Cosign Bundle
Cosign stores the signature and certificate in a YAML bundle file (`.sig` is deprecated; we use `.yaml` bundles). We upload this to a separate "artifacts" repository or keep it in S3/GCS alongside the image.

When an application pulls an image, it doesn't just check `docker pull`; it performs a side-car verification:

```bash
# Client-side verification script deployed on edge nodes
cosign verify --key https:// Fulcio/Rekor \
  -r rekor.sigstore.dev \
  docker.internal.corp/api-gateway:${CI_COMMIT_SHA}
```

If this returns non-zero, the pod orchestrator (Kubernetes) rejects the image pull. This is a "hard fail" strategy. I have seen too many teams implement "soft fails" where the app logs a warning but still runs untrusted code. Do not do that.

## Failure Modes and Honest Critiques

After deploying this architecture to our staging environment, we hit several unexpected issues. Here are the honest critiques of my design choices.

### 1. The "Reproducible" Myth
I assumed reproducible builds would make us immune to supply chain attacks. **They do not.**
If a maintainer manually modifies the Dockerfile in production (which happens when you need to quickly patch a CVE and push), reproducibility breaks. Worse, if the builder's OS has been compromised (e.g., `apt-get` logs overwritten with backdoored packages), your reproducible build will contain the malware.
*Lesson:* Reproducibility is necessary but not sufficient. You still need supply chain scanning (Trivy/Grype) and strict network isolation.

### 2. Cosign Key Rotation Nightmare
Our initial setup used a static Kubernetes Secret containing a private key for signing. This was a single point of failure. If that secret got rotated incorrectly, we lost our ability to sign new images until we re-established the CA chain or recovered the old key.
*Correction:* We now use **Rekor** (transparent log) and **Sigstore's Identity API** tied to OIDC tokens from our Git provider. This means keys are ephemeral and short-lived. The tradeoff is a slight increase in latency during signing (network round-trip to Fulcio), but it eliminates the risk of a long-term private key compromise going undetected for years.

### 3. Signature Verification Latency
In our high-throughput ingress layer, verifying every image signature against Rekor adds roughly 20-40ms latency per pod startup if the network to Sigstore is congested. In an edge environment with poor connectivity, this caused timeouts.
*Fix:* We implemented a "cache-busting" mechanism where we cache the public keys and certificate bundles locally on the edge nodes for 24 hours, refreshing them automatically via a lightweight cron job or systemd timer. This assumes the Rekor public log is available; in air-gapped environments, you must bundle the key material inside the verification binary image.

### 4. Storage Backups vs. Signing
We discovered that backing up our `registry` volume includes the `.docker/config.json` (which stores push/pull credentials), but Cosign signatures are not stored on the disk unless explicitly saved as blobs in a separate object store. If we lose the registry disk, we lose all signed images.
*Correction:* We changed our backup strategy to treat the registry data (Docker layers) and the artifact repository (where `.sig` bundles live) as distinct objects in our S3/OSS bucket. Restoring just the S3 bucket without the Docker layers results in unverified images. This is annoying for admins but required by compliance.

## Final Thoughts

This setup provides a robust supply chain:
1.  **Replication:** Ensures we didn't introduce new bits by accident or via toolchain poisoning.
2.  **Signing:** Provides cryptographic proof of integrity and identity at the time of build.
3.  **Verification:** Enforces non-negotiable trust boundaries at runtime.

However, don't treat this as a silver bullet. The security relies entirely on your OIDC provider being uncompromised and your registry's internal network being truly isolated. If an attacker gains read access to your private registry (e.g., via a misconfigured S3 bucket or stolen Docker socket), they can push unverified images that bypass Cosign checks entirely unless you also verify the *source* IP address of the pusher in your CI pipeline logs.

In our final architecture, we log every `docker push` attempt with detailed metadata and correlate it with the GitLab webhook signature. If a push happens from an unexpected internal IP without a valid CI token, the registry daemon rejects it before it even reaches the Docker engine API.
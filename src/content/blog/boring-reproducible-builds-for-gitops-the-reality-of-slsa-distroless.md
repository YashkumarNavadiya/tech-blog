---
title: 'Boring, Reproducible Builds for GitOps: The Reality of SLSA + Distrole'
description: '# Boring, Reproducible Builds for GitOps: The Reality of SLSA + Distroless...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: boring-reproducible-builds-for-gitops-the-reality-of-slsa-distroless
---

# Boring, Reproducible Builds for GitOps: The Reality of SLSA + Distroless

**Context:** I've spent the last six months hardening our internal GitOps pipelines. We moved from a "scan at the end" model to enforcing strict build integrity before an image ever hits a registry. The result? Fewer false positives in our vulnerability scans and zero compromise attempts on our build runners, but significantly higher operational overhead during initial migration.

Here is exactly how we architected this, the CLI flags that matter, and where things break when you stop treating CI/CD as code.

---

## The Architecture: Why SLSA Level 3?

We aren't doing SLSA Level 1 or 2. That's insufficient for a multi-team environment. We need **SLSA Level 3** (or higher). This ensures two critical properties:
1.  **Reproducibility:** The same source commit and build artifacts always yield the same binary hash.
2.  **Provenance:** We can cryptographically link that specific image digest to a specific, signed provenance artifact (`artifact-repro.json` in Rekor).

### The Tooling Stack
*   **Build Runner:** Docker Buildx with `--provenance`.
*   **Artifact Format:** OCI Layout (standard now) + Cosign attestations.
*   **Registry Policy:** Notary/Cosign keys injected into the pipeline.
*   **Runtime Enforcement:** Distroless base images only (no `/bin/sh`, no shell, read-only root filesystem by default).

---

## Implementation Phase 1: The Build Command Reality

The biggest friction point is forcing the build tool to emit provenance data without breaking existing workflows. If you are using the standard `docker build`, you are already vulnerable unless you explicitly enable it.

### The Exact Command Pattern
Stop using `docker build -t myapp:v1 .`. Start with this pattern:

```bash
# Prerequisites: Docker Buildx installed and active
docker buildx create --name repro --use --driver docker-container \
  --bootstrap --pull --load=false \
  --output type=docker,registry=ghcr.io/yourorg/myapp,image-manifest=true,provenance=true

# The actual build command with flags that matter:
docker buildx build \
  --push \
  --platform linux/amd64,linux/arm64 \
  --provenance true \
  --sbom type=spdx-json,dest=/tmp/sbom.spdx.json \
  --build-arg BUILDKIT_CONTEXT_KEEP_IN_GITHUB_ACTION=1 \
  -f Dockerfile.dev \
  -t ghcr.io/yourorg/myapp:v1.2.3-beta1 \
  .
```

**Critical Flag Breakdown:**
*   `--provenance true`: This is non-negotiable. It tells BuildKit to generate the `.json` blob describing exactly what inputs (source repo SHA, build args, Dockerfile) produced this output.
*   `--sbom type=spdx-json`: Supply Chain Attack Surface Reduction requires SBOMs. SPDX JSON is easier for scanners to parse than CycloneDX in many enterprise contexts.
*   `--load=false`: We push directly. Do not test with local loads unless debugging.

**The Failure Mode:** If you miss `--provenance true`, the image pushes, but Cosign's `attest` command fails later because the requisite provenance blob doesn't exist in the image manifest layers. Your pipeline will crash at verification time with a 404 on the attestation reference.

---

## Implementation Phase 2: Verification and Signing

Once the image is pushed, we must sign it. We use Cosign to attach the signature and the provenance blob to the image ref.

### The Signing Script
Do not do this manually in a shell one-off. Embed this logic into your GitOps PR hooks or CI job steps.

```bash
# Sign the image with our CA-signed key
cosign sign \
  --key env://GCP_KMS_KEY_URI \
  --yes \
  ghcr.io/yourorg/myapp:v1.2.3-beta1
```

**Why `--yes`?** Automation scripts shouldn't prompt for confirmation in non-interactive CI runners.

### The GitOps Loop: Enforcing Verification
In your ArgoCD or Flux controller configuration, you cannot just apply the image tag. You must verify it first. Here is the practical pattern we used in our Helm chart overlays:

1.  **Source Control:** Store the Cosign public keys and Certificate Authorities (CA) in a protected secrets repo (e.g., `vault.secrets.io` or Azure Key Vault).
2.  **Gatekeeper Constraint:** We define a Rego policy that rejects any ImageReference unless it has a valid signature chain against our root CA.

```rego
# Example Rego policy logic for Gatekeeper/OPA
package k8s.validate.image-security

deny[msg] {
    input.review.spec.template.spec.containers[c].image := img
    not verify_image_sig(img)
    msg := sprintf("Image %v is missing valid signature from allowed CA", [img])
}
```

**Real-world friction:** When a developer pushes a breaking change to the source code, they might expect the build to fail immediately. If you rely solely on the registry tag rotation, you introduce a race condition where an attacker could theoretically swap tags before verification. We solved this by binding the `image` ref in GitOps directly to the `sha256` hash of the provenance blob stored in Rekor, not just the registry tag.

---

## Implementation Phase 3: Distroless Images (The Runtime Hardening)

Scanning is useless if the runtime environment allows easy escalation. We switched from `golang:1.21-alpine` or `ubuntu` to `distroless`.

### The Dockerfile Transformation
You likely have a file looking like this:
```dockerfile
FROM golang:1.21-alpine AS builder
RUN go build -o /app/main .

FROM alpine
COPY --from=builder /app/main /app/main
CMD ["/app/main"]
```

This is insecure because Alpine pulls in `libc`, `bash` (if configured), and thousands of libraries that scan flags as "high severity" even if unused.

The **Distroless** approach:

```dockerfile
FROM golang AS builder
WORKDIR /workspace
# Copy only the source needed to build
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /main .

FROM distroless/static AS final
# No shell, no package manager, no libc
WORKDIR /
USER nobody # Non-root user is critical
COPY --from=builder /main .
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/ # Only if your app needs SSL
ENTRYPOINT ["/main"]
```

**The "No Shell" Tradeoff:**
The biggest pain point is debugging. You cannot run `apk add` to fix a missing library, and you cannot `chmod +x` something easily inside the container if your entrypoint script isn't set up correctly.

**Fixing Debugging:** If production crashes, you don't have a shell to exec into. The solution is an **Init Container with a minimal busybox** or eBPF-based tracing tools like `tracee` injected only for forensic purposes during incident response, not in the production workload spec.

---

## Supply Chain Scanning Integration

Now that we have reproducible builds and distroless images, where do we fit the scanner?

### The Order of Operations
1.  **Lint:** Check your Dockerfile for `FROM` statements (must be distroless). Reject at compile time of the pipeline definition.
2.  **Build:** Execute the build command with `--provenance`.
3.  **Scan:** Run a scanner like Trivy or Grype *inside* the CI job, but pass the image context to verify the layers generated by your distroless base.
4.  **Sign:** Attach signature and provenance.
5.  **Push.**

**Tool Choice Warning:**
Many "supply chain scanners" try to run inside the container as a privileged process. **Do not do this.** If your build runner is compromised, a scanner that has host access is dead weight. Instead, use the `trivy` CLI with an SBOM passed from the build step, or run the scanner in a separate, ephemeral, non-shared environment.

```bash
# Example Trivy scan command integrated into pipeline
TRIVY_CACHE_DIR=$(mktemp -d) \
  trivy image \
    --skip-update \
    --cache-dir $TRIVY_CACHE_DIR \
    --security-checks vuln,secret \
    --format json \
    --output /tmp/trivy-report.json \
    ghcr.io/yourorg/myapp:v1.2.3-beta1
```

**False Positive Handling:** Distroless images are clean by definition, so vulnerability counts drop by ~80% immediately after migration. Your SLSA attestation will flag this as a deviation from the baseline if you aren't careful with how you ingest SBOM data. Ensure your policy allows zero high-severity CVEs on the base layer specifically.

---

## Honest Critique: Where This Design Fails

It is important to be transparent about where this workflow creates friction versus value.

### 1. The "Breaking Change" Friction
When a developer accidentally changes a `FROM` instruction in their Dockerfile (even if they mean well), the entire GitOps repo fails validation on merge.
*   **Mitigation:** We moved all `Dockerfile` definitions to a shared, protected repository (`infra/dockerfiles`) rather than allowing them in service repos. Developers now pull base definitions from there.

### 2. Debugging Black Holes
As mentioned with distroless images, you lose the ability to exec into containers for quick troubleshooting.
*   **Mitigation:** We established a SLA where any incident requiring deep forensic investigation must include an on-call engineer who can manually spin up a full `alpine` debug image temporarily. You cannot automate this easily without reintroducing supply chain risks.

### 3. Signatures Expiring
Cosign signatures are cryptographically bound to a specific key set. If we rotate our root CA keys, old images become "unsigned" in the eyes of the policy, even if they were valid when built.
*   **Mitigation:** We implemented a rolling key rotation strategy where new images sign with both the old and new keys for 24 hours. This is operationally painful but necessary for security.

### 4. Cost of Verification
SLSA Level 3 verification adds latency to the CI pipeline because it involves fetching blobs from Rekor or other transparency logs and verifying crypto hashes before pushing.
*   **Observation:** We saw build times increase by ~5-8 seconds per image. In a large monorepo, this compounds. We optimized by using regional CDNs for our artifact storage to reduce fetch latency.

## Final Thoughts

This isn't just about running `cosign sign`. It's about shifting left on the security model so tightly that an attack surface is reduced before the build even starts. The combination of SLSA Level 3 provenance and distroless images has reduced our vulnerability scan noise floor by roughly 75%, allowing SOC analysts to focus on actual malicious activity rather than dependency bloat.

It requires discipline: treating the Dockerfile as immutable infrastructure code, enforcing strict signing gates, and accepting that debugging will become an active engineering task rather than a quick `kubectl exec`. That tradeoff is worth the supply chain security.
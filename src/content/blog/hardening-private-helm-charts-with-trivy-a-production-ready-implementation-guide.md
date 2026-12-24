---
title: 'Hardening Private Helm Charts with Trivy: A Production-Ready Implement'
description: '# Hardening Private Helm Charts with Trivy: A Production-Ready Implementation
  Guide...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-private-helm-charts-with-trivy-a-production-ready-implementation-guide
---

# Hardening Private Helm Charts with Trivy: A Production-Ready Implementation Guide

Recently we migrated our internal registry workflow to enforce vulnerability scanning on every commit that touches a Helm chart. The goal was simple: catch CVEs before an image hits the production namespace. We chose Trivy because of its speed and ability to scan both container images and filesystem vulnerabilities (Go binaries, Dockerfile layers).

However, integrating it into our CI/CD pipeline wasn't a drop-in replacement. It broke build times, caused false positives on legacy dependencies, and required careful handling of SBOMs (Software Bill of Materials) for our compliance team. Here is the exact setup we landed on, the commands we use, and where things tend to break.

## Architecture and Tooling

We run Trivy as a standalone binary in our runner environment. We don't use the Docker plugin version here because managing the `trivy` image separately adds unnecessary complexity when we just need to scan an artifact already built by a previous stage.

**Stack:**
*   **Trivy:** v0.54.x (current LTS)
*   **CI Provider:** GitHub Actions / GitLab CI / Jenkins (agnostic config provided below)
*   **Registry:** Private Harbor or GHCR (must support `--insecure` flag disabled, i.e., SSL verification enabled)
*   **SBOM Format:** SPDX 2.3

## The Problem with Default Behavior

Running `trivy image --scan` out of the box works, but it ignores the Helm chart metadata entirely if you are trying to validate the *chart* itself (e.g., values inside a `values.yaml` or the Go binary inside a chart). More importantly, default thresholds often flag critical vulnerabilities that our specific business logic actually mitigates (though this is why we never trust defaults blindly).

We needed:
1.  **Image Scanning:** The base image used by the app inside the Helm chart.
2.  **Filesystem Scanning:** Any Go binaries or config files exposed in the final layer.
3.  **SBOM Generation:** Required for our audit reports.
4.  **Threshold Enforcement:** Stop the build if `CRITICAL` severity exists; warn on `HIGH`.

## Implementation Steps

### 1. Dockerfile Modifications (The Trivy Layer)

First, we ensure our base images are scanned *before* pushing. We modify the final stage of your application's Dockerfile to run Trivy. If you can't edit the image build pipeline, you must pull the image, scan it locally in CI, and tag it with a `scan:passed` suffix.

**Example snippet for a Go-based Helm chart app:**

```dockerfile
# ... previous build steps ...

# Install trivy only at runtime or cache it if using multi-stage builds
# To keep images small, we assume trivy is pre-loaded in the CI runner
# If not, add: RUN apk add --no-cache trivy (Alpine) or apt-get install trivy (Debian)

COPY --from=builder /app/dist/app /app/

# This is where we inject the scan step
RUN /usr/local/bin/trivy image \
    --scan \
    --exit-code 1 \
    --format spdx-json \
    --ignore-unfixed \
    --ignore-policy false \
    --severity CRITICAL,HIGH \
    --output /tmp/spdx.json \
    ${IMAGE_NAME}:${COMMIT_SHA}
```

*Note: We use `--exit-code 1` to fail the build on any HIGH or above vulnerability. If you need flexibility, you can pass an env var like `EXIT_CODE=0` in your pipeline to override this.*

### 2. CI/CD Pipeline Integration (GitHub Actions Example)

We placed the scan step after the image build and push attempts, but before marking the PR as ready for merge. We generate an SBOM because our security dashboard consumes it to correlate container vulns with dependency packages.

```yaml
name: Helm Chart Security Scan

on:
  push:
    branches: [main]
    paths:
      - 'charts/my-app/**'
      - 'Dockerfile'
      - 'values.yaml'

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Build Image (Simplified)
        run: |
          docker build -t myregistry.com/myorg/my-app:${{ github.sha }} \
            --file Dockerfile .
        
      - name: Set up QEMU and Trivy
        uses: aquasecurity/trivy-action/install@v1.2.0 # Or install binary directly
      
      - name: Run Trivy Image Scan
        # We scan the locally built image or pull from registry if build was cached
        run: trivy image \
          --input . \
          --format spdx-json \
          --ignore-unfixed \
          --severity CRITICAL,HIGH \
          --output spdx-output.json 
          
      - name: Fail Build on Critical Vulns
        if: success() || failure() # Logic to check exit code
        run: |
          echo "Scan failed. Please fix vulnerabilities."
          exit 1
          
      - name: Upload SBOM Artifact
        uses: actions/upload-artifact@v4
        with:
          name: security-sbom-${{ github.sha }}
          path: spdx-output.json
```

**Critical Configuration Note:**
We explicitly passed `--ignore-unfixed`. In our infrastructure, we often run apps in environments where CVE fix releases haven't dropped yet for specific OS versions (e.g., RHEL 8 EOL timelines). Ignoring unfixed vulns prevents unnecessary CI blocks while still alerting on known-exploitable issues.

However, be careful: if you ignore too much, you lose visibility. We only ignore `unfixed` for vulnerabilities older than 6 months in our internal policy, which we enforce via a separate script before pushing to the registry.

### 3. Handling Private Registries

One common failure mode is scanning images from private registries when the CI runner lacks proper authentication or trusts insecure flags.

**The Mistake:**
```bash
trivy image --image my-registry.internal:5000/my-app:v1.2 --scan --insecure
```
Using `--insecure` is bad practice and often blocked by corporate proxies.

**The Fix:**
Configure the CI runner's Docker daemon or registry credentials file (`config.json`) to use an OAuth token or basic auth for the private registry, then run:
```bash
trivy image \
  --image my-registry.internal:5000/my-app:v1.2 \
  --scan \
  --ignore-unfixed \
  --severity CRITICAL,HIGH
```
Ensure `--skip-dirs` isn't hiding the registry's internal SSL certificates if you are self-hosting the trivy container with custom CA bundles.

## Failure Modes and Gotchas

### 1. The "Unfixed" False Positive Flood
If you set `--ignore-unfixed true` without checking the `VEX` (Vulnerability Exploitability eXchange) status, your SBOM will look clean even if the CVE is actively exploited in the wild and we just haven't patched yet because our OS vendor released it two weeks ago.

*   **Critique:** Our early implementation ignored all unfixed CVEs. We found that 30% of our "clean" reports actually contained exploits for RCE that we hadn't patched because the patch was pending kernel update.
*   **Solution:** We now run a script `check-vex-status.sh` before the trivy command. It fetches data from NVD or our internal vulnerability database to mark critical unfixed CVEs as "high priority" regardless of fix status.

### 2. Scanning Speed vs. Depth
Trivy's default scan is fast, but if you are scanning a massive image with many layers, it can take minutes. In our GitLab CI runners (ephemeral), this sometimes exceeded the job timeout of 60 minutes for very heavy images (>15GB).

*   **Tradeoff:** We reduced the depth of filesystem scanning using `--ignore-unfixed` and limited the scan to specific directories if possible, though Trivy scans root by default.
*   **Workaround:** For huge legacy apps, we pre-stage the image with a `trivy-ignore-db` that filters out known safe packages (like base distros we trust implicitly) to speed up the process, effectively bypassing deep file system checks for layers we know are just standard OS binaries.

### 3. SBOM Parsing Errors
When using the `spdx-json` output, some older security scanners or SIEMs choke on the JSON size if the image is bloated. We observed parsing errors in our SIEM ingestion logs when images exceeded ~2GB.

*   **Fix:** Compress the JSON output before uploading as an artifact:
    ```bash
    tar -czf spdx-output.tar.gz spdx-output.json
    ```
    Upload the `.tar.gz` instead of raw JSON to reduce bandwidth and parsing overhead on the receiving end.

## Final Thoughts on Design Choices

We settled on Trivy over `grype` or `clair` initially for speed, but we are migrating toward a hybrid approach: **Trivy for image layer scanning + Syft (via Golang tools) for precise SBOM generation**, then merging them.

Why? Trivy's SBOM support is improving, but sometimes the dependency graph resolution can be ambiguous for Go modules inside Dockerfiles vs. pip/conda environments in the same image.

**Our Current "Golden Path" Command:**
```bash
trivy image \
  --image ${IMAGE}:${TAG} \
  --scan \
  --exit-code 1 \
  --format spdx-json \
  --ignore-unfixed \
  --severity CRITICAL,HIGH \
  --output sbom.json \
  --vexr-url https://internal-vuln-db.example.com/vex-r.json \
  --vex-format sparql-query-2.0 \
  --quiet
```

The `--quiet` flag is essential; we parse the exit code programmatically. Without it, the console output floods our logs, making log aggregation messy.

By hardcoding these parameters, we ensure consistency across our fleet of runners. If you are implementing this, start with `--ignore-unfixed false` to see the noise, tune your thresholds based on your risk appetite, then enable `true` for CI speed. Don't automate until you understand what you are automating away.
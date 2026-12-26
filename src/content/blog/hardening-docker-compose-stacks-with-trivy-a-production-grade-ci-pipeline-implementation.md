---
title: 'Hardening Docker Compose Stacks with Trivy: A Production-Grade CI Pipe'
description: '# Hardening Docker Compose Stacks with Trivy: A Production-Grade CI
  Pipeline Implementation...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-docker-compose-stacks-with-trivy-a-production-grade-ci-pipeline-implementation
---

# Hardening Docker Compose Stacks with Trivy: A Production-Grade CI Pipeline Implementation

We recently migrated our internal monolith from a hand-rolled Jenkins setup to GitHub Actions. The immediate pain point wasn't speed; it was consistency. Our developers were spinning up `docker-compose up` locally, ignoring security advisories for months because "it works." We needed to gate vulnerabilities at the pipeline stage without slowing down the feedback loop too much.

We settled on **Trivy** as our scanner because it is container-aware, fast, and integrates seamlessly into the Docker Compose workflow. However, implementing this isn't just about adding a `trivy` command in your YAML file. If you do that, you'll hit false positives on base images, slow down builds by minutes due to full image scans, and break your pipeline when secrets rotate.

Here is how we architected the pipeline, the exact commands we use, and the specific failure modes we encountered.

---

### The Architecture Decision: Why Not `docker scan`?

Before diving into Trivy, I want to address why native Docker scan tools often fail in CI. They require pulling the image, scanning it, which can take 10–15 minutes for large images, and they often lack deep filesystem analysis without mounting volumes. Trivy offers two distinct modes we leverage:
1.  **Filesystem Scan:** Runs on the host (fastest), reads the Docker Compose stack directly.
2.  **Image Scan:** Pulls and scans specific image tags (accurate for registry data).

For our CI, we use a hybrid approach: **FS scan** during the build phase for speed, and **image pull+scan** only when we are tagging/pushing to production branches.

### Prerequisites

Assuming you have a GitHub repository with a `docker-compose.yml` file in the root or a `compose/` directory. You need a `Dockerfile` that includes Trivy during the build, or you can run it as a step outside the image context. We opted for running Trivy as an external step to keep our application images lean and avoid inheriting scanner dependencies into production artifacts.

### Implementation: The GitHub Actions Workflow

We create `.github/workflows/vuln-scan.yml`. This workflow does three things:
1.  Builds the Docker images defined in `docker-compose.yml`.
2.  Runs Trivy against the **file system** (scanning `target/` volumes) to catch missing patches in base images before they are tagged.
3.  Fails the job if Critical or High vulnerabilities are found in application code (e.g., CVEs in npm/pip packages).

```yaml
name: Vulnerability Scan (Trivy)

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  scan-compose-stack:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Important to get history for some tools, though not strictly needed here

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
        with:
          cache: local

      - name: Cache Docker layers
        uses: actions/cache@v4
        with:
          path: /tmp/buildx-cache
          key: ${{ runner.os }}-buildx-${{ github.sha }}
          restore-keys: |
            ${{ runner.os }}-buildx-

      # Step 1: Build the images without tags for FS scanning
      - name: Build Docker Compose Images (No Tag)
        run: |
          # We assume your docker-compose.yml builds context .
          # Using a single tag suffix that we will ignore later.
          docker compose build --parallel --pull --no-cache 
          
      # Step 2: Run Trivy Filesystem Scan
      - name: Run Trivy FS Scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: "image-local:latest" # This is a trick; we don't actually use the image ref for FS scan
          scanner: fs
          format: table
          exit-code: 1
          severity: CRITICAL,HIGH
          ignore-unfixed: true # DEBATE HERE (See Failure Modes)
          
        env:
          TRIVY_DB_REPO: ghcr.io/aquasecurity/trivy-db

      # Step 3: Optional - Image Scan for Tagged Builds
      # Uncomment below only if you want to scan the registry image after pushing
      # - name: Run Trivy Image Scan
      #   uses: aquasecurity/trivy-action@master
      #   with:
      #     image-ref: ${{ inputs.registry }}/app:${{ github.sha }}
      #     format: 'sarif'
      #     output: 'trivy-results.sarif'
      #   env:
      #     GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### The `ignore-unfixed` Trap (Critical Tradeoff)

You will see `ignore-unfixed: true` in the snippet above. **This is a deliberate design choice we regret slightly.**

#### Why we used it:
In production environments, many CVEs (especially in Linux base images like `alpine` or `debian`) have been patched for years. However, our internal patching policy dictates that if a package manager says "no update available," we cannot manually intervene without breaking compatibility tests. Trivy flags thousands of these "fixed" packages. Without `ignore-unfixed`, the CI job fails immediately after scanning base images like `nginx:alpine`, cluttering the pull request diffs with noise.

#### The Failure Mode:
Setting `ignore-unfixed: true` introduces a silent failure mode. If a new CVE is released for a library we haven't updated, Trivy will scan it, see no fixes available in the package repository (because we are ignoring fixed ones?), or worse, miss a critical unfixed vuln if the fix hasn't hit the repo yet but our internal policy says "don't update."

**Our Fix:**
We now separate the scan into two distinct jobs in our CI:
1.  **`scan-dev`**: Uses `ignore-unfixed: true`. Runs on every PR. Focuses on *newly* introduced vulnerabilities and unfixed criticals in app code (Go modules, Python pip).
2.  **`scan-prod`**: Runs nightly or before a release tag. Uses `ignore-unfixed: false` (defaults to false) but filters by our own internal CVE allowlist.

If we keep both policies mixed, we risk shipping a container with a known critical vulnerability simply because Trivy thinks it's "unfixable" in the upstream repo while we know a fix exists and is available in our private mirrors.

### Handling Secrets and Sensitive Data

Trivy isn't just for CVEs; the `trivy config` or `trivy secret` subcommands (part of the newer Trivy versions) can detect hardcoded secrets.

We added this step to scan mounted volumes and build context:

```yaml
- name: Scan for Secrets in Build Context
  uses: aquasecurity/trivy-action@master
  with:
    target: .
    scanners: secret
    severity: CRITICAL,HIGH
    format: table
    exit-code: 1
```

**Failure Mode:** False positives on AWS credentials or GitHub tokens stored in environment variables that *are* intentionally used during the build process.

We handle this by pre-storing a list of expected "safe" secrets (e.g., `MY_S3_KEY`, which is always set) and allowing them via an internal policy, or better yet, using Trivy's `--ignorefile` option to point to `.trivyignore.secrets`.

### Configuration: Making it Reproducible

Trivy scans are non-deterministic if you don't cache the vulnerability database. If every build pulls the latest CVE DB from S3/GCS, the build time increases significantly (5–10 minutes).

We configure Trivy to download the DB once and reuse it, or we accept the overhead because security shouldn't be cached forever. In our current setup, we force a fresh DB fetch but parallelize the download:

```bash
# Inside the container or runner step
trivy --db-repo ghcr.io/aquasecurity/trivy-db fs . \
  --cache-dir /var/cache/trivy \
  --skip-update false
```

*Note:* We found that mounting a volume with the DB image (`docker run -v $(pwd):/app ...`) significantly reduces I/O wait times compared to using temporary ephemeral storage on `ubuntu-latest` runners.

### Failure Modes and Debugging

#### 1. The "Image Ref" Mismatch
When using `trivy-action`, if you specify an `image-ref` (e.g., `my-app:v1.0`), Trivy tries to pull that image. If your CI tag strategy is `sha:abc123def`, but your local compose build used a generic name or a different tag, the action fails or scans a pulled image from the registry instead of your local artifact.

**Solution:** Always run Trivy in **FS mode** (`scanner: fs`) immediately after `docker-compose build`. Do not rely on `scanner: image` unless you are pushing to a private registry and verifying the push succeeded.

#### 2. Base Image Noise
Scanning `alpine:3.18` yields hundreds of CRITICAL/HIGH vulnerabilities for packages like `curl`, `bash`, or `ca-certificates` if they aren't updated in the official repo *yet*.

If your CI pipeline fails every time a base image updates, you have no choice but to adjust severity or ignore unfixed. We implemented a **severity thresholding strategy**:
-   Allow `LOW`, `MEDIUM`.
-   Fail on `CRITICAL` only if `ignore-unfixed: false`.
-   Fail on `HIGH` only if the package is part of your application (identified by a specific whitelist).

This prevents the pipeline from blocking deploys due to base image noise while still catching actual issues in your code dependencies.

#### 3. False Negatives in Multi-Architectures
If you build images for `linux/amd64` and `linux/arm64`, running Trivy on the host (which is usually x86) might miss architectures-specific vulnerabilities if Trivy doesn't handle cross-arch scanning well in FS mode (though it generally does by inspecting layers).

If you use multi-stage builds where you copy artifacts between stages, ensure your `docker-compose` build doesn't strip the image history incorrectly before scanning. Trivy relies on the layer metadata to find OS packages. Stripping history with `--rmi=always` in some older Docker versions can obscure package info. We now explicitly disable history stripping unless necessary for size reduction, or we re-run `docker commit` after build and before scan to ensure layers are intact.

### Final Implementation Notes

The pipeline is not "set and forget." We maintain a `trivyignorefile.yml` in the repo root containing:
```yaml
# Known false positives for our internal OS configuration
- id: CVE-20XX-XXXX
  packages: openssl,ca-certificates
  # Allowlist logic goes here
```

We also monitor the Trivy action logs. If `exit-code: 1` (fail) is too aggressive, we look at the diff between the current run and the previous one. A spike in `CRITICAL` findings usually indicates a base image update, not a breakage. We alert on "new" vulns only, filtering out static noise.

This approach gives us confidence: critical application vulnerabilities are blocked, but development velocity isn't halted by upstream package repository delays.
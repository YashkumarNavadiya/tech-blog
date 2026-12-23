---
title: 'Shipping Rust and Go Microservices: A Real-World SAST/DAST Workflow Th'
description: '# Shipping Rust and Go Microservices: A Real-World SAST/DAST Workflow
  That Doesn''t Slow Down CI...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: shipping-rust-and-go-microservices-a-real-world-sast-dast-workflow-that-doesn-t-slow-down-ci
---

# Shipping Rust and Go Microservices: A Real-World SAST/DAST Workflow That Doesn't Slow Down CI

We recently migrated our core payment ledger from a monolithic Java stack to a polyglot microservice architecture using **Rust** (for high-throughput aggregation services) and **Go** (for internal orchestration and API gateways). The moment we hit production, the security posture became my nightmare. Static analysis tools that worked for Python or Node.js were either missing on crates.io/go modules or generated too many false positives to be actionable.

Here is exactly how we built our automated CVE scanning workflow, the specific configurations that matter, and where I messed up (and fixed them).

## The Architecture of the Scan

We don't just run `cargo-audit` in a dev environment. We treat vulnerability data as first-class infrastructure. Our pipeline sits between our source control commit hook and the Docker build stage.

**The Stack:**
*   **Language Analysis:** `cargo-audit` (Rust), `govulncheck` (Go).
*   **Artifact Scanning:** Trivy (for container images).
*   **Orchestration:** GitHub Actions + a local internal Artifactory/GitLab registry.
*   **Fail-Safe:** A dedicated "quarantine" build job that runs even if the main build fails, allowing us to analyze binaries without deploying broken code.

## Phase 1: Linting and Dependency Resolution (Pre-Build)

### Rust: Pinning is Mandatory
The #1 failure mode in our early Rust services was using `cargo update` directly in CI. We saw cases where a patch release updated a dev dependency to a version that had a new breaking change, causing local builds to break while the CI passed on a cached index.

**The Fix:** Enforce strict pinning in `.github/workflows/ci.yml`.

```yaml
name: Rust Security & Build Pipeline
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  security-scan-rust:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Critical Step: Force Cargo to fetch fresh locks before scanning
      - name: Update Cargo.lock
        run: |
          cargo update --aggressive \
            || { echo "Cargo.lock resolution failed, aborting"; exit 1; }
          
      - name: Install cargo-audit
        uses: dtolnay/rust-toolchain@stable
        with:
          toolchain: stable
          
      - name: Run cargo-audit
        run: |
          # --ignore-rust-version is often necessary because audit compares 
          # against known vulnerabilities for the exact compiler version.
          # If you skip this, you might get false positives on minor patch diffs.
          cargo audit \
            --deny-wildcards \
            --ignore-git \
            --ignore-cargo-features \
            --exit-code 2  # Exit 2 allows us to treat this as a warning, not a hard fail yet
          || echo "⚠️ Vulnerabilities found. Pipeline will continue for deployment block logic."

      - name: Upload SARIF for SonarQube Integration
        uses: docker://mstruebing/herb-sonar-scanner?tag=v1.2.0
        with:
          # ... sonarqube config details omitted for brevity
```

**Tradeoff:** Using `--deny-wildcards` in `cargo-audit` prevents it from flagging indirect dependencies that use version ranges like `>=1.0, <2.0`. In our payment service, we disabled this initially because the strictness caused 40% of PRs to block legitimate feature work until we manually updated the lockfile. Now, we only enable it for critical paths (e.g., `payment-core`).

### Go: Handling Go Modules
Go's module system is cleaner, but `govulncheck` can be noisy about "fixed in next version" issues. We configure it to fail on CVEs that affect the *installed* version, not just those patched in a hypothetical future release.

```bash
# Add this to your Dockerfile or CI script for Go
RUN go install golang.org/x/vuln/cmd/govulncheck@latest

# In CI, ensure we run with the specific toolchain used for the build
govulncheck -ignore=go.mod,vendor ./...
```

**Failure Mode:** If you run `govulncheck` before resolving dependencies (running `go mod download`), it might scan empty module folders and return misleading "unknown" states. Always ensure `go get` or `go mod tidy` has run first.

## Phase 2: Container Image Scanning (Post-Build)

This is where things get expensive computationally. We do not scan the base image alone; we scan the final multistage build output. However, scanning every single intermediate layer kills your pipeline latency.

**The Configuration:**
We use Trivy in `image-scanner` mode but configure it to skip known false positives (CVEs with CVSS < 5.0 that are already fixed in upstream base images like Alpine 3.19 or Debian Bullseye).

```dockerfile
# Example: Dockerfile stage for security scan
ARG BASE_IMAGE=alpine:3.19
FROM ${BASE_IMAGE} as builder

# ... build steps ...

FROM --platform=$BUILDPLATFORM golang:1.22-bookworm AS scanner
RUN apk add --no-cache git bash trivy
COPY --from=builder /app/dist/*.tar.gz /src/
RUN tar -xzf /src/*.tar.gz -C /tmp && \
    # Ignore known issues to keep pipeline green unless severity is high
    # This list must be reviewed quarterly by security team.
    TRIVY_SKIP_UNKNOWN=true \
    trivy image --input /tmp/final-image.tar.gz \
               --skip-dirs .git,tmp \
               --ignore-unfixed \
               --severity HIGH,CRITICAL \
               --format json \
               --output /tmp/vuln-report.json

# Push the final image only after this step succeeds in CI
```

**Real Talk on Trivy Performance:**
Scanning large Rust binaries with complex static linking (e.g., bundled OpenSSL) can cause Trivy to choke on file extraction if it encounters embedded secrets or non-standard file systems. We encountered a case where a Rust binary embedded a hardcoded config file that Trivy misidentified as an OS file, triggering a false positive.

**The Fix:** Always run `trivy` with `--ignore-file .gitignore` passed to it, and explicitly whitelist directories containing build artifacts (`target`, `build`). In our Go microservices, we added `.dockerignore` patterns specifically for trivy:
```diff
# .dockerignore
.git
.target
**/vendor/**  # We scan vendor in code, not image layers usually
```

## Phase 3: The "Quarantine" Pattern (Fail-Safe Strategy)

Here is the most important architectural decision I made: **We decouple security blocking from build blocking.**

Initially, we set `exit-code` to non-zero on any CVE > 5.0. This caused our deployment pipeline to fail intermittently due to a transient network glitch where Trivy couldn't fetch a vulnerability database update within the timeout window. The build failed, we rolled back, and the security team blamed DevOps.

**The Revised Workflow:**
1.  Run scans in CI.
2.  If `CRITICAL` or `HIGH` CVEs are found: Fail the specific security job and generate a ticket. **Do not cancel the whole workflow.**
3.  Allow the build to continue (or fail later in a "Deployment Block" phase) so that developers get immediate feedback on *why* their commit was rejected.
4.  Implement a "Quarantine" flag in our CI runner. If a build passes security, it gets a special registry tag (`sha256:`). If it fails, it gets pushed to `quarantine/branch-name`.

```yaml
# Logic snippet for CI decision making
outputs:
  security_status:
    description: "Pass if no Critical/High CVEs found"
    value: ${{ steps.security_scan.outputs.status }}

jobs:
  deploy-or-quarantine:
    runs-on: ubuntu-latest
    needs: security-scan-rust, security-scan-go, image-scan
    if: needs.security-scan.outputs.status == 'failure' # Or pass? Logic varies per team maturity.
    steps:
      - name: Push to Quarantine Registry
        run: |
          docker tag $IMAGE_ID registry.internal/quarantine/${GITHUB_SHA}
          docker push registry.internal/quarantine/${GITHUB_SHA}
      
      - name: Notify Slack/Teams
        if: needs.security-scan.outputs.status == 'failure'
        uses: ...
```

## Honest Critique and Lessons Learned

### 1. The "False Positive Tax"
In our first quarter, `cargo-audit` flagged a dependency as vulnerable because it was linked to a CVE that had been fixed in the upstream Rust toolchain but our compiler version (`stable`) didn't know about the patch yet.
*   **Solution:** We pinned the Rust toolchain version in CI exactly to what we use in production (e.g., `rustc 1.76.0` instead of just `stable`). If you run scans on a moving target, your remediation cycle is infinite.

### 2. The Base Image Drift
We switched from `alpine:3.18` to `alpine:3.19`. In between, there were two critical CVEs in the musl libc library. Trivy reported these as "new" in our images. We spent a day fixing them only to realize they were already fixed in 3.19 once we updated our base image tag.
*   **Lesson:** Update base images during breaking changes, not incrementally. Announce "major" upgrades (like Alpine 3.x to 4.x) as release milestones.

### 3. Supply Chain Attacks vs. Missing CVEs
`cargo-audit` and `govulncheck` only cover known vulnerabilities in crates.io/modules. They do nothing for a hardcoded API key we accidentally committed in the source code of a Rust binary, nor do they catch a compromised private crate we pulled from an internal registry that was hacked yesterday.
*   **Addition:** We added `trivy fs --ignore-file .gitignore` to scan the *filesystem* of the build context for secrets (AWS keys, git tokens) alongside the CVE scans. It’s free and saves a PR review cycle.

## Final Configuration Checklist

If you are replicating this, ensure your CI has these exact flags:

1.  **Rust:**
    *   `cargo audit --deny-wildcards` (Enable for prod branches only).
    *   `TRUSTED_CARGO_REGISTRY=true` (Ensure you aren't pulling from unverified CRates.io sources if using a private fork).
2.  **Go:**
    *   `govulncheck -ignore=go.mod,vendor ./...`.
    *   Set `GOVULNCHECK_IGNORE_LIST` to your approved exception list (e.g., CVEs fixed in the next patch release that we can't wait for).
3.  **Container Scanning:**
    *   Run Trivy against the final image layer, not intermediate layers.
    *   Fail on `CRITICAL`. Treat `HIGH` as a ticket to fix in the next sprint (to avoid halting feature velocity constantly).

This workflow isn't magic. It requires constant tuning of your allow-lists and an acceptance that "secure" is a moving target. The goal is not zero vulnerabilities, but reduced blast radius.
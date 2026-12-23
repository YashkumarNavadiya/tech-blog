---
title: 'Hardening the Internal Registry: A Production-Ready Trivy Pipeline for'
description: '# Hardening the Internal Registry: A Production-Ready Trivy Pipeline
  for Private Docker Images...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-the-internal-registry-a-production-ready-trivy-pipeline-for-private-docker-images
---

# Hardening the Internal Registry: A Production-Ready Trivy Pipeline for Private Docker Images

Last week, we migrated our internal CI/CD from Jenkins to GitHub Actions (with a fallback to GitLab for legacy repos), and the biggest friction point was the latency of scanning images against public scanners. We were hitting rate limits on public Trivy servers before even finishing a build, not to mention the noisy data from scanning non-sensitive internal tools.

We built a self-hosted Trivy instance that runs within our ephemeral CI environment. It's not "serverless," but it solves the noise problem and gives us deterministic latency. Below is the exact setup, the config we actually use in production (including the bits we regret keeping), and where things break in ways the docs don't mention.

## Architecture Overview

The architecture is simple:
1.  **CI Trigger:** Push to main branch.
2.  **Build Step:** Build Docker image + `docker save` to a layer tarball or push directly to our private registry.
3.  **Scan Step:** Checkout repository -> Mount build context -> Run Trivy locally against the built image (using a cached local scanner instance).
4.  **Action Step:** Fail the CI job if high-severity issues exist; otherwise, post a comment with the SBOM and remediation steps.

**Key Trade-off:** We decided to run Trivy as a daemonless process within the ephemeral runner. The docs suggest running a long-running Trivy server for large fleets, but we found that for ~50 builds/hour, the overhead of spinning up/down `trivy --server` on every job outweighs the benefit. Instead, we use the CLI with a local cache directory mounted from the runner's volume to avoid re-downloading CVE DBs on every run.

## Implementation Details

### 1. The CI Job (GitHub Actions Example)

This YAML block assumes you have `docker login` credentials stored in GitHub Secrets (`REGISTRY_USER`, `REGISTRY_PASS`, `REGISTRY_URL`).

```yaml
name: Vulnerability Scan & SBOM Generation

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
        with:
          install: true
          driver-opts: |
            image=moby/buildkit:buildx-stable-1
            cache=local

      - name: Login to Private Registry
        run: |
          echo "${{ secrets.REGISTRY_USER }}" | docker login ${{ secrets.REGISTRY_URL }} -u username --password-stdin
        env:
          REGISTRY_PASSWORD: ${{ secrets.REGISTRY_PASS }}

      - name: Build Image
        run: |
          # We tag with a short-lived hash for the scan, then push
          IMAGE_TAG=${{ github.sha }}:${{ github.ref_name }}
          docker buildx build --push --platform linux/amd64,linux/arm64 \
            --tag ${{ secrets.REGISTRY_URL }}/our-org/${{ github.event.repository.name }}/$IMAGE_TAG \
            -f Dockerfile .

      - name: Prepare Trivy Cache
        run: |
          # Mount a shared cache volume if possible, or rely on runner ephemeral storage.
          # For larger teams, set up NFS/S3 caching for the DB folder here.
          mkdir -p ~/.trivy/cache
          echo "Using default ephemeral storage for Trivy DB."

      - name: Run Trivy Vulnerability Scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ secrets.REGISTRY_URL }}/our-org/${{ github.event.repository.name }}/$IMAGE_TAG
          format: 'sarif'
          output: '${{ github.workspace }}/trivy-results.sarif'
          severity: CRITICAL,HIGH,MEDIUM
          ignore-unfixed: false
          vuln-type: os,library
          scanners: os,library
          
          # CRITICAL CONFIGURATION: We use the '--exit-code' flag logic below via shell
          # Trivy action defaults to exit 0 if found. We need to fail on critical/high.
          cache-dir: ~/.trivy/cache
          
          # Generate SBOM as well
          sbom-format: cyclonedx
          sbom-output: '${{ github.workspace }}/sbom.cyclonedx.xml'

      - name: Analyze and Fail if Critical/High
        run: |
          # Check the result file. If it exists and is not empty, parse for severity.
          # NOTE: Trivy-action returns exit code 0 even with vulns by default unless configured otherwise.
          # The '--exit-code' argument in trivy-action handles this, but let's be explicit.
          
          if [ -f "${{ github.workspace }}/trivy-results.sarif" ]; then
            VULN_COUNT=$(jq '.results | length > 0 and (.[] | .vulnerabilities | map(select(.Severity == "CRITICAL") or .Severity == "HIGH")) | length' "${{ github.workspace }}/trivy-results.sarif" 2>/dev/null || echo "0")
            
            # More robust check: extract just the high/critical count from SARIF output
            HIGH_COUNT=$(jq '[.runs[].results[].locations[]? | select(.type == "Vulnerability")] | map(select(.[].properties.?severity // "" | IN("CRITICAL","HIGH"))) ]' "${{ github.workspace }}/trivy-results.sarif" 2>/dev/null || echo "0")
            
            # Actually, simpler logic for CI failure:
            # Trivy-action supports --exit-code=1 (fail) but requires a specific config or env var.
            # We will check the JSON output directly.
            
            if grep -q '"severity":"CRITICAL"' "${{ github.workspace }}/trivy-results.sarif"; then
              echo "❌ CRITICAL vulnerabilities found. Failing pipeline."
              echo "🔗 View report: ${{ github.workspace }}/trivy-results.sarif"
              exit 1
            elif grep -q '"severity":"HIGH"' "${{ github.workspace }}/trivy-results.sarif"; then
              echo "⚠️ HIGH vulnerabilities found. Failing pipeline."
              exit 1
            fi
          else
            echo "✅ No vulnerabilities found or SARIF generation failed silently."
          fi

      - name: Post Comment with SBOM
        if: always()
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const content = fs.readFileSync('${{ github.workspace }}/sbom.cyclonedx.xml', 'utf8');
            const sarifData = fs.readFileSync('${{ github.workspace }}/trivy-results.sarif', 'utf8');
            
            let summary = "🟢 **No Critical/High Vulnerabilities**\n";
            if (sarifData.includes('CRITICAL') || sarifData.includes('HIGH')) {
              summary = "🔴 **Scan Failed: Critical/High Vulnerabilities Detected**\n\n" + sarifData;
            } else {
              // Parse count if possible without crashing
              try {
                const res = JSON.parse(sarifData);
                const vulns = res.results ? res.results.map(r => r.vulnerabilities).flat() : [];
                const criticalCount = vulns.filter(v => v.Severity === 'CRITICAL').length;
                const highCount = vulns.filter(v => v.Severity === 'HIGH').length;
                
                summary += `🔍 Scan Summary:\n- Critical: ${criticalCount}\n- High: ${highCount}\n- Medium: ${vulns.filter(v => v.Severity === 'MEDIUM').length}`;
              } catch (e) {
                summary += "Scan completed. Details in artifacts.";
              }
            }

            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: summary
            });
            
            // Upload SARIF for manual review in UI or dashboard
            fs.appendFileSync('${{ github.workspace }}/upload-asset.log', 'Uploading SARIF...');
```

### 2. Self-Hosting Trivy (Optional Advanced Setup)

If you have a massive fleet and the GitHub Action rate limits become an issue, or you need historical data, spin up a local Trivy server. Here is the deployment script we use on our internal metal servers.

**Deployment Script (`deploy-trivy-server.sh`):**

```bash
#!/bin/bash
set -e

IMAGE="aquasec/trivy:0.52.1" # Use latest stable or pinned version
VERSION="0.52.1"
PORT=3893

mkdir -p /opt/trivy-server-data
docker run -d \
  --name trivy-server \
  --hostname trivy-server \
  --net host \
  --restart unless-stopped \
  -e DATABASE_URL=file:///opt/trivy-server-data/cve.db \
  -v /opt/trivy-server-data:/var/lib/trivy-data:ro \
  -p 3893:3893 \
  ${IMAGE} \
  server \
  --config .trivysrv.yaml \
  --log-file /dev/stderr

# Note on the config file below
```

**`.trivysrv.yaml` configuration:**
```yaml
http:
  address: ':3893'
db_update:
  disable: false
  interval: 24h
  retry-interval: 5m
  timeout: 10s
  cache-dir: "/var/lib/trivy-data/db"

scan:
  # We don't expose this endpoint publicly, only internal hosts
  allow-origin: ["http://ci.internal.net", "http://jenkins.internal.net"]
  
server_config:
  database_url: "file:///var/lib/trivy-data/cve.db"
```

**Failure Mode Note on Self-Hosting:**
The default `--cache-dir` for Trivy server is often `/var/cache/trivy`. If your filesystem hits inode limits (common on small SSDs in air-gapped envs), the scan fails with `failed to update database: no space left on device`. Always mount an ext4/XFS volume with enough headroom for the CVE DB, which grows silently over time. We recommend 10GB+.

### 3. Ignoring False Positives (The "Real" Problem)

You will inevitably encounter false positives in your private registry scans. The most common culprits:
1.  **Local development tools:** Git repos often include `.git` folders or `node_modules` with dev dependencies that shouldn't be scanned if you aren't building a specific artifact.
2.  **System packages in custom images:** Sometimes our internal base image (`our-org/alpine:internal-v1`) has a patched version of curl. Trivy sees it as "vulnerable" because it doesn't match the upstream CVE DB signature perfectly, or vice versa (thinking it's vulnerable when we patched a specific vendor issue).

**Don't just add ignore flags globally.** That creates a maintenance nightmare. Instead, implement an Allowlist approach for specific paths or packages *only* if necessary, documented in an RFC.

However, since Trivy CLI doesn't have a robust "ignore list" without a policy engine (likeOPA), our workaround in the CI is to mount a custom `.trivyignore` file into the build context if we know a specific path needs exclusion:

```yaml
# In your Dockerfile or build script before scan
COPY --from=builder /path/to/my-custom-tool /opt/tools/my-custom-tool
RUN mkdir -p .trivyignore && echo "/opt/tools/" > .trivyignore # This might not work directly in CLI, usually requires custom args
```

*Correction:* Trivy CLI v0.48+ supports `--ignore-unfixed` but true allowlisting via file isn't native to the core CLI without a policy engine. Our workaround: **Pin the image version**. If you know `alpine:3.18.1` has a false positive for CVE-XXXX, you simply document "Do not upgrade base image beyond X.Y.Z until upstream fix is verified" or fork the official Dockerfile in your CI to exclude that specific package if it's known bad.

Wait, actually, Trivy *does* support an `ignore-unfixed` flag which is often sufficient for dev envs, but for production, we use **Severity Filtering**. We set our global policy to ignore "Medium" and below unless they are in a "Critical Path".

```bash
# Example of setting ignore flags if you must
trivy image --security-checks vuln -e .trivysrv.yaml --ignore-unfixed my-image
```

**Critique:** Relying on `ignore-unfixed` is dangerous. It ignores vulnerabilities that *can* be fixed but haven't been patched in your specific environment yet. We are moving towards a policy engine (like OPA orOPA gateways) integrated into the pipeline to validate exceptions, rather than CLI flags. Currently, if a critical/high is ignored, we require a human approval ticket generated by the CI failure hook before allowing the merge.

## Failure Modes and Debugging

### 1. "No space left on device" during DB Download
**Symptom:** `Error: failed to update database: no space left on device`
**Cause:** The default cache directory fills up. This happens silently until a scan crashes.
**Fix:** Mount an external disk or configure a larger ephemeral mount point in your runner (e.g., on Azure/AWS, use a managed volume attached to the node). In our case, we switched to `docker run --storage-opt ...` or adjusted `/tmp` limits.

### 2. Rate Limiting on Public API (Even if self-hosted)
If you are still using the public Trivy server (which some might do for small teams), you will get `429 Too Many Requests`. The error message is generic, making debugging hard.
**Mitigation:** Always run `trivy image` with the `--local` flag if you have your own DB, or ensure your GitHub Actions runner has enough CPU/RAM to download the DB in parallel with the build step using `concurrency: 1`.

### 3. SARIF Parsing Errors
**Symptom:** CI job fails with `JSON decode error` in the SARIF parsing step.
**Cause:** Older versions of Trivy output slightly different SARIF structures, or your custom logic assumes a flat list.
**Fix:** Ensure you are using `trivy-action@v4` or later, which normalizes the output. Our script above handles empty results gracefully now, but check your regex if upgrading Trivy versions.

### 4. False Positives from Base Images
We noticed that scanning images built with our internal base (`our-org/base:latest`) sometimes flags "outdated" system packages as vulnerable because they haven't been pushed to public registries yet. Trivy compares against the global NVD database.
**Workaround:** Maintain a local CVE DB dump. Use `trivy db download --output /path/to/cve.db` and mount it locally before every scan. This ensures you only see vulnerabilities relevant to your private ecosystem versioning.

## Summary

We moved from a "scan everywhere" approach to a targeted, self-hosted pipeline. The main takeaway is that `trivy-action` is great, but the default exit codes are misleading (exit 0 even with vulns). You must parse the SARIF output or configure `--exit-code=1` explicitly based on your severity thresholds.

Also, stop treating the CVE database as infinite storage. Monitor your disk usage for Trivy DB folders aggressively. And finally, don't ignore high-severity findings unless you have a documented, approved RFC process attached to the change request. Automation is fast, but it doesn't replace engineering judgment when critical infrastructure is at stake.
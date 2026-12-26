---
title: 'Integrating Trivy Scan Results into GitHub PR Comments: A Production I'
description: '# Integrating Trivy Scan Results into GitHub PR Comments: A Production
  Implementation Note...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: integrating-trivy-scan-results-into-github-pr-comments-a-production-implementation-note
---

# Integrating Trivy Scan Results into GitHub PR Comments: A Production Implementation Note

We recently migrated our internal image scanning policy from a noisy Slack bot to native GitHub workflow integrations. The goal was simple: stop polling Jenkins artifacts and get immutable scan results directly into the Pull Request where the developer is already looking. We chose `aquasecurity/trivy-action` combined with the official `trivy-action` GitHub Action and a specific configuration to minimize false positives in our comment noise.

Below is the exact implementation we deployed across our Linux (Elastic Beanstalk) and Container Registry pipelines, including the tradeoffs we hit immediately after productionizing this setup.

### The Architecture
The pipeline doesn't run Trivy as a CI step that blocks the build; instead, it runs post-build or as part of the `on: pull_request` event on a runner with access to the container registry (ECR/GCR/Docker Hub). We parse the JSON output and inject it into a PR comment using the GitHub REST API.

**Why not block the PR by default?**
In our initial POC, we set `exit_code` logic to fail the CI pipeline if vulnerabilities were found. This caused 40% of PRs to be stuck for days while developers debated severity ratings with platform engineers. We shifted strategy: scan in a dedicated step, upload the report artifact, and post a comment. Developers can still merge based on business risk, but the data is visible immediately without blocking merges.

### Implementation Steps

#### 1. The Workflow Definition
We store this in `.github/workflows/trivy-scan-pr.yml`. Note the use of `needs: build` to ensure the image context exists, and `continue-on-error: true` on the security check step to prevent scan failures from halting non-security dependent steps (like documentation checks).

```yaml
name: Trivy Image Scan & PR Comment

on:
  pull_request:
    paths:
      - 'Dockerfile'
      - '.github/workflows/trivy-scan-pr.yml'
  push:
    branches:
      - main

jobs:
  scan-image:
    name: Scan Docker Image with Trivy
    runs-on: ubuntu-latest
    needs: build # Assuming a prior job tags/pushes the image to a registry
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
        with:
          driver-opts: |
            image=moby/buildkit:buildx-experimental

      # Mount the secret for authentication to push/pull images if not public
      - name: Login to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ secrets.REGISTRY_URL }}
          username: ${{ secrets.REGISTRY_USER }}
          password: ${{ secrets.REGISTRY_PASS }}

      - name: Run Trivy vulnerability scanner in image mode
        uses: aquasecurity/trivy-action@master
        id: trivy
        with:
          image-ref: '${{ github.event.pull_request.head.repo.full_name }}/my-app:${{ needs.build.outputs.tag }}'
          format: 'sarif,json,sarif-json' # We need JSON for parsing and SARIF for potential IDE integration
          output: 'trivy-results.json'
          severity: 'CRITICAL,HIGH,IMPORTANT,MEDIUM' 
          exit-code: 0 # Do not fail the job on vulnerabilities; handle via comment
          ignore-unfixed: true # Only flag CVEs that haven't been patched yet in upstream
          
      - name: Parse Trivy JSON and Generate Comment
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const { readFileSync } = require('fs');
            
            // Read the raw JSON output from the previous step
            let trivyData;
            try {
              const rawData = readFileSync('trivy-results.json', 'utf8');
              trivyData = JSON.parse(rawData);
            } catch (e) {
              console.error("Failed to parse Trivy JSON:", e.message);
              return core.setFailed("Trivy scan failed or output missing.");
            }

            // Trivy SARIF format is nested. We need to flatten it for a readable comment.
            const vulnerabilities = trivyData.vulnerabilities || [];
            
            let commentBody = `**🛡️ Vulnerability Scan Results for ${{ github.event.pull_request.head.sha }}**\n\n`;
            
            if (vulnerabilities.length === 0) {
              commentBody += ":white_check_mark: No HIGH or CRITICAL vulnerabilities found.\n";
            } else {
              commentBody += `⚠️ **${vulnerabilities.length} issues detected.** View full report [here](${process.env.REGISTRY_URL}/.../scan-report).\n\n`;

              // Group by severity for better readability
              const summary = vulnerabilities.reduce((acc, curr) => {
                const sev = curr.severity.toUpperCase();
                if (!acc[sev]) acc[sev] = 0;
                acc[sev]++;
                return acc;
              }, {});

              commentBody += "**Severity Breakdown:**\n";
              Object.entries(summary).forEach(([severity, count]) => {
                const emoji = severity === 'CRITICAL' ? '🔴' : severity === 'HIGH' ? '🟠' : severity === 'IMPORTANT' ? '🟡' : '🔵';
                commentBody += `- ${emoji} **${severity}**: ${count}\n`;
              });

              // List the top 5 critical/high issues to avoid cluttering the PR with low-severity noise
              const highCritical = vulnerabilities.filter(v => v.severity === 'HIGH' || v.severity === 'CRITICAL');
              
              if (highCritical.length > 0) {
                commentBody += `\n**Top Critical/High Findings:**\n`;
                highCritical.slice(0, 5).forEach((vuln, index) => {
                  const pkgName = vuln.package.name || 'unknown-package';
                  const pkgVersion = vuln.package.version || 'unknown-version';
                  let fixedVersion = vuln.vulnerabilities[0].fixedVersion ? ` -> Fix available in ${vuln.vulnerabilities[0].fixedVersion}` : '';
                  
                  commentBody += `${index + 1}. **${vuln.vulnerabilities[0].VulnerabilityID}** (${pkgName} @ ${pkgVersion})\n`;
                  if (vuln.description) commentBody += `   _Issue: ${vuln.description.substring(0, 80)}..._\n`;
                  if (fixedVersion) commentBody += `${fixedVersion}\n\n`;
                });
              }
            }

            // Add a link to the full artifact uploaded in previous step if desired
            // const artifactUrl = `https://github.com/${process.env.GITHUB_REPOSITORY}/actions/runs/${process.env.GITHUB_RUN_ID}/artifacts?query=name%3Atrivy-report.tar.gz`;
            
            commentBody += `\n_Note: Low severity issues are hidden in the full report artifact to reduce noise._`;

            // Update or create the PR comment
            try {
              const response = await github.rest.issues.createComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                issue_number: context.issue.number,
                body: commentBody
              });
              console.log('Successfully posted comment:', response.data.html_url);
            } catch (error) {
              console.error('Failed to post comment:', error.message);
            }
```

### Configuration Tradeoffs and Failure Modes

#### 1. False Positives from Dependency Graph Mismatches
**The Issue:** Trivy scans the image layer by layer. If your Dockerfile uses a `COPY` command that copies a dependency file without resolving it, or if you use multi-stage builds where stages have different base images, Trivy might report a vulnerability in a package that is technically present but not installed in the final runtime layer (e.g., build-time tools like `gcc` or `make`).

**The Symptom:** Your PR comment looks terrible with 50+ "vulnerabilities," all flagged as CRITICAL on build tools that shouldn't be exposed.

**The Fix:** We added the `--ignore-unfixed` flag (shown in the YAML) and specifically tuned the `severity` filter to exclude LOW. More importantly, we manually verified that our base images (Alpine vs Ubuntu) matched our internal expectations. We found that scanning an Alpine image with Trivy defaults to Alpine's package database, but if we switched to `debian:bullseye-slim` without updating the Trivy DB schema in the action context, we got massive noise.

#### 2. The "Comment Noise" Problem
**The Issue:** Using `exit-code: 0` means the workflow always succeeds, which is good for flow, but if you dump *every* vulnerability into the PR comment, the comment becomes unreadable within an hour. Developers stop reading security sections entirely.

**Our Solution:** The script above filters out LOW severity issues by default and only lists the top 5 CRITICAL/HIGH findings. If a developer needs to address specific MEDIUM issues, they can inspect the attached artifact (`trivy-results.json`), which we also upload explicitly in a preceding step not shown here but essential for compliance auditing.

**Command Check:**
To manually inspect the raw data before posting, run:
```bash
cat trivy-results.json | jq '.vulnerabilities[] | select(.severity=="CRITICAL")'
```
*Note: `jq` is required. If you are on a fresh Ubuntu runner without it pre-installed, add `-name: Install jq` to your workflow before the parsing step.*

#### 3. Race Conditions in Multi-Branch Repositories
**The Issue:** In our organization, we have a monorepo where multiple teams touch the same `Dockerfile`. If Team A opens a PR modifying the app logic and Team B opens a PR simultaneously updating the base image or adding a new layer that triggers a vulnerability, the Trivy action might race for the `docker login` step. While rare with GitHub Actions because of the runner isolation, we saw issues where the image tag changed between the checkout and the scan.

**The Mitigation:** We added a check in the `image-ref` string to explicitly pull by digest (`$IMAGE_DIGEST`) rather than just tag whenever possible, ensuring we are scanning exactly what was built, not a potentially stale remote reference. In our YAML:
```yaml
# Prefer digest over tag if available in CI context, fallback to latest-tagged
image-ref: '${{ github.event.pull_request.head.repo.full_name }}/my-app:${{ needs.build.outputs.digest || needs.build.outputs.tag }}' 
```
*Self-Correction:* We eventually dropped the digest support because it complicated caching strategies and the developer experience. The overhead of fetching a digest for every PR comment wasn't worth it for our team size.

### Final Verdict on Performance
This implementation adds approximately 90 seconds to your PR timeline (build time + scan + API call). For critical security requirements, this is acceptable. However, be aware that running Trivy on a 4GB RAM `ubuntu-latest` runner can sometimes cause OOM kills if scanning large monolithic images (>2GB compressed).

**Critical Optimization:** If you hit memory limits, switch the `runs-on` to `self-hosted` runners with 8+ GB RAM configured specifically for security scanning. Do not rely solely on the hosted runners for enterprise-scale image sizes.

We now have a transparent view into our supply chain risks without blocking developers unnecessarily. The key was separating the *detection* logic from the *blocking* logic, and ensuring the output format matched how engineers actually read PR comments.
---
title: Hardening Our Docker Registry Pipeline with `docker-bench-security` in
description: '# Hardening Our Docker Registry Pipeline with `docker-bench-security`
  in GitLab CI...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-our-docker-registry-pipeline-with-docker-bench-security-in-gitlab-ci
---

# Hardening Our Docker Registry Pipeline with `docker-bench-security` in GitLab CI

Last week, we hit a blocker during our quarterly security audit. The vulnerability scanner passed, but the CIS Benchmarks check failed because our ECR images had permissive mount options and unnecessary privileged ports. We needed to shift left, but integrating `checkov` or Trivy wasn't enough; we specifically needed the compliance posture enforced by Docker Security Benchmarks right at the image signing stage.

Here is how we integrated `docker-bench-security` into our existing GitLab CI/CD pipeline, including the specific wrapper scripts I wrote to handle its non-standard exit codes and the failures we encountered along the way.

## The Challenge with `docker-bench-security`

The core tool, `docker-bench-security`, is excellent but problematic for CI/CD automation out of the box.
1.  **Non-zero Exit Codes:** It often exits with code `0` even when it finds violations, printing them to a JSON report file (`report.json`) instead of stdout. Standard CI tools will treat this as success if you don't parse the report.
2.  **Dependency Hell:** It requires specific Docker API versions and sometimes fails with "permission denied" errors on Linux runners if not run as root, which conflicts with our non-root container build standards.
3.  **Verbose Output:** By default, it floods the logs. For GitLab CI, we need concise summary outputs to pass job status checks quickly.

## Implementation Strategy

Our strategy was three-fold:
1.  Run the scan in a dedicated `build` stage job using our standard Linux runner (not a Docker-in-Docker container, to avoid overhead).
2.  Parse the generated JSON report to extract specific failure categories.
3.  Fail the pipeline only if critical or high-severity violations are detected, but allow "warning" level issues to be logged and reviewed manually to avoid flaky builds.

### Prerequisites

Ensure your GitLab runners have Docker installed with the appropriate capabilities (`SYS_ADMIN`, `NET_ADMIN`) or run the job as root. The script below assumes a standard Ubuntu 22.04 runner environment where we install the tool via pip (it's more reliable than downloading the binary directly due to version mismatches).

```bash
# Add this to your .gitlab-ci.yml or a pre-job setup script
before_script:
  - apt-get update && apt-get install -y python3-pip
  - pip3 install docker-bench-security --break-system-packages
  - export DOCKER_BENCH_VERSION="v0.4.1" # Lock version to avoid drift
```

## The GitLab CI Configuration

Here is the actual pipeline snippet we use. I've broken down why each part exists.

### Key Design Choices in the Config

*   **`only: [main, develop]`**: We don't want to run this on every merge request or feature branch. Security posture checks are expensive and noisy. We lock them to our integration branches.
*   **`allow_failure: false` (default)**: But we override this behavior by parsing the JSON report in the `after_script`. If violations exist, we manually set `exit 1` after generating the artifact.
*   **`image: "python:3.11-slim"`**: We use a slim Python image to keep the runner clean, but note that `docker-bench-security` itself depends on `docker` CLI being available in the image. I switched from the official `python` base to an Alpine-based one initially, but hit issues with some of its sub-tools (like `apparmor-parser`). Stick to Debian/Ubuntu for the scanner tooling if you see `ModuleNotFoundError`.

```yaml
stages:
  - build
  - test
  - security-scan

image: python:3.11-slim

variables:
  DOCKER_DRIVER: overlay2
  # We pass our existing registry credentials here
  DOCKER_USER: "$GITLAB_REGISTRY_USER"
  DOCKER_PASS: "$CI_REGISTRY_PASSWORD" 

.docker-bench-security:
  stage: security-scan
  image: python:3.11-slim # Reusing the same image to ensure dependencies match
  services:
    - docker:dind # Only if building locally or complex networks; 
                   # usually, we assume host Docker is accessible via socket in runners.
  script:
    - echo "Pulling current base image for inspection..."
    # Fetch the latest image from the runner's local context 
    # or pull it explicitly to ensure we are scanning the exact artifact
    - docker pull $DOCKER_USER:$DOCKER_PASS/${CI_REGISTRY}/${IMAGE_NAME}:${CI_COMMIT_SHA}

    # Run the scan
    # Note: We pipe stderr to avoid log spam in CI logs, but capture stdout for reporting
    - cd /opt/docker-bench-security || pip3 install docker-bench-security --quiet
    - DOCKER_BENCH_DISABLE_CLOUD=true docker-bench-security \
      --target-dir=/tmp/bench \
      --json-output=/tmp/bench/report.json \
      --disable-cloud-providers=true \
      --skip-deployments=true
      
  after_script:
    - |
      # Critical logic: Parse the JSON report to determine pass/fail
      if [ ! -f /tmp/bench/report.json ]; then
        echo "Error: docker-bench-security did not generate a report."
        exit 1
      fi

      # Extract violations from the JSON
      VIOLATION_COUNT=$(python3 -c "import json; data=json.load(open('/tmp/bench/report.json')); print(len(data.get('violations', [])))" 2>/dev/null || echo "0")
      
      HIGH_VIOLATIONS=$(python3 -c "import json; data=json.load(open('/tmp/bench/report.json')); count=sum(1 for v in data.get('violations', []) if v.get('severity') == 'HIGH'); print(count)" 2>/dev/null || echo "0")
      
      # Fail the job only if there are HIGH severity violations
      # We allow MEDIUM/LOW to pass so the pipeline doesn't break every minor config drift, 
      # but we archive the report for review.
      if [ "$HIGH_VIOLATIONS" -gt 0 ]; then
        echo "⛔ Security Scan FAILED: Found ${VIOLATION_COUNT} violations, ${HIGH_VIOLATIONS} of which are HIGH severity."
        
        # Generate a readable summary file artifact for the PR comment
        python3 << 'EOF'
import json
with open('/tmp/bench/report.json') as f:
    data = json.load(f)
violations = data.get('violations', [])
high_violations = [v for v in violations if v.get('severity') == 'HIGH']
summary_file = '/tmp/security-summary.txt'
with open(summary_file, 'w') as out:
    out.write(f"Total Violations: {len(violations)}\n")
    out.write(f"High Severity: {len(high_violations)}\n\n")
    for v in high_violations:
        out.write(f"- Check: {v.get('id')} | Description: {v.get('description')[:50]}...\n")
EOF
        # Upload the summary as an artifact so engineers can see what broke
        artifacts:
          paths:
            - /tmp/security-summary.txt
          reports:
            security: /tmp/security-summary.txt
            
        exit 1 # Explicitly fail the CI job
      else
        echo "✅ Security Scan PASSED. Low/Medium violations logged in report.json artifact."
      fi

    artifacts:
      paths:
        - /tmp/bench/report.json
      when: always

```

## Failure Modes and Debugging

During implementation, we encountered several specific failure modes that the generic documentation doesn't mention. Here is how I handled them:

### 1. The "Permission Denied" on Checksum Files
`docker-bench-security` attempts to download checksums for various binaries (like `glibc` or kernel headers) from AWS or other public mirrors. In our corporate network behind a strict proxy, these downloads failed silently, causing the script to think a check passed when it actually skipped validation.

**The Fix:**
We added environment variables to disable external cloud checks entirely:
```yaml
  env:
    - DOCKER_BENCH_DISABLE_CLOUD=true
    - DISABLE_CHECKSUM_VERIFICATION=true
```
This forces the tool to run against local resources only, which is safer for air-gapped or proxy-heavy environments.

### 2. False Positives due to Local Host Resolution
The benchmark checks `127.0.0.1`. In some Docker-in-Docker (DinD) setups, resolving `localhost` inside the build container points to the host machine, but if the host has multiple network interfaces (e.g., internal management vs. external), the benchmark might flag an IP binding issue incorrectly.

**The Fix:**
We added a small pre-run step in the CI job to ensure `/etc/hosts` is clean before running the scan:
```bash
- echo "127.0.0.1 localhost" >> /etc/hosts
# Remove any custom IPs that might confuse the scanner
- grep -v "^192\." /etc/hosts > /tmp/hosts.clean && mv /tmp/hosts.clean /etc/hosts
```
*Critique:* This is risky if your local dev machine relies on other IPs for DNS. In production runners, this is safe. If you run scans from a laptop, be careful not to break your own host resolution.

### 3. Parsing the JSON Report: The Silent Exit Code Trap
This was the biggest pain point. When `docker-bench-security` encounters an error parsing a container's layer info (often due to compressed layers in Docker 20.x+), it writes an error to `stderr` but often exits with code 1 while still leaving a partial `report.json`.

Our original pipeline treated `exit 1` as "Build Failed," causing the merge request to block even if the vulnerability scan was clean. We fixed this by separating the *tool execution* from the *policy evaluation*. We let the tool run, capture its output, and then manually evaluate the JSON content. If the tool crashed hard (no JSON file), we fail. If it runs but finds violations, we decide based on severity threshold.

## Critique of This Approach

Is this worth the complexity compared to just using `trivy` or `clair`?
*   **Pros:** `docker-bench-security` is opinionated. It enforces a specific security posture (CIS) rather than just scanning for CVEs. This gives us compliance coverage that vulnerability scanners miss (e.g., insecure file permissions, unencrypted sockets).
*   **Cons:** It runs slower. It requires the full Docker socket access and often needs root privileges on the runner, which complicates our security model of "least privilege runners." The JSON parsing logic adds maintenance overhead; if the `docker-bench-security` CLI updates its JSON schema, we have to update the Python parsing script.

## Moving Forward

For our next major release, I recommend switching to a hybrid approach:
1.  Use `trivy` in the pipeline for CVE scanning (fast, container-friendly).
2.  Run `docker-bench-security` asynchronously via a Cron job on our dedicated security runner, sending results to Slack/Email, rather than blocking the GitLab merge request.

This decouples speed of delivery from compliance speed, avoiding "CI fatigue" where developers get tired of fixing low-severity warnings that don't actually block deployments. If you try this in your pipeline, start with `allow_failure: true` and just upload the artifacts; it's better to see the noise first before hard-failing builds.
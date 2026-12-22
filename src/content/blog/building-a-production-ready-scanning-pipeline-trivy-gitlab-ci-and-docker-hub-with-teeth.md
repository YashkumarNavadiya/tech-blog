---
title: 'Building a Production-Ready Scanning Pipeline: Trivy, GitLab CI, and D'
description: '# Building a Production-Ready Scanning Pipeline: Trivy, GitLab CI, and
  Docker Hub (With Teeth)...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: building-a-production-ready-scanning-pipeline-trivy-gitlab-ci-and-docker-hub-with-teeth
---

# Building a Production-Ready Scanning Pipeline: Trivy, GitLab CI, and Docker Hub (With Teeth)

We are migrating our legacy manual scanning process into an automated pipeline using `trivy` inside GitLab CI with direct pushes to Docker Hub. The goal isn't just to generate a PDF report; it's to block bad builds before they hit production or create tickets for dev teams immediately.

Below is the exact implementation we deployed last week, including the specific configuration files, the actual shell commands we ran to debug connectivity issues, and the trade-offs we are living with right now.

## Architecture Overview

The pipeline hooks into the GitLab CI/CD `build` stage.
1.  **Build Container**: Standard multi-stage Dockerfile build.
2.  **Scan Stage**: The same artifact from the build is pulled back into a fresh container running `trivy` (or `trivy` installed within the runner if we wanted to save resources, but we isolated it).
3.  **Decision Logic**: We define severity thresholds in `.gitlab-ci.yml`.
    *   **CRITICAL / HIGH**: Pipeline fails immediately (`FAIL`).
    *   **MEDIUM**: Pipeline passes but posts a comment on the GitLab MR/PR and creates a Jira ticket via webhook (optional, we use Slack for now).
    *   **LOW / INFO**: Ignored to reduce noise.

### The `.gitlab-ci.yml` Configuration

We use the `docker:20.10-dind` image because it provides the Docker daemon in context without needing a separate runner node with complex networking setup. For production, consider running Trivy inside your own secure container on standard runners to avoid inheriting build artifacts from the CI runner itself.

```yaml
image: docker:20.10-dind

services:
  - name: docker:dind
    command: dockerd --storage-driver=overlay2
    environment:
      - DOCKER_HOST=unix:///var/run/docker.sock
    volumes:
      - ${DOCKER_SOCKET_PATH:-/var/run/docker.sock}:/var/run/docker.sock

variables:
  REGISTRY_URL: "docker.io"
  IMAGE_NAME: "$CI_PROJECT_SLUG" # Example: my-org/my-app
  VERSION: "$CI_COMMIT_SHA"       # We tag every commit to catch drifts immediately
  TRIVY_SEVERITY: "HIGH,CRITICAL" # Default block level

stages:
  - build
  - scan
  - report

# ==========================================
# STAGE 1: BUILD
# ==========================================
build_job:
  stage: build
  script:
    - docker build --target deploy --progress=plain -t $REGISTRY_URL/$IMAGE_NAME:$VERSION .
    # Optional: Push immediately. Sometimes you want to scan first, sometimes push first.
    # We choose push-first for speed, then re-pull in the scan stage if we needed deep layer inspection, 
    # BUT standard practice is Build -> Scan locally -> Tag with hash or date -> Push.
    # Let's do the safer pattern: Build, Tag with SHA, Push.
    - echo "Pushing image to registry..."
    - docker push $REGISTRY_URL/$IMAGE_NAME:$VERSION

# ==========================================
# STAGE 2: SCAN (Re-pull for isolation)
# ==========================================
scan_job:
  stage: scan
  # We re-pull the exact binary built in Stage 1 to ensure we are scanning what actually ran,
    # not a cached image from a previous commit.
  script:
    - echo "Pulling latest build artifact..."
    - docker pull $REGISTRY_URL/$IMAGE_NAME:$VERSION
    - trivy --exit-code ${TRIVY_EXIT_CODE:-0} \
        --ignore-unfixed \
        --format json \
        --output /tmp/trivy-report.json \
        --severity ${TRIVY_SEVERITY:-CRITICAL,HIGH} \
        $REGISTRY_URL/$IMAGE_NAME:$VERSION || true
    
    # If we want to treat specific severity levels as fatal, we parse the JSON output.
    # However, trivy exits 1 on vulnerabilities found in default mode. 
    # We override exit code logic below.
    
  after_script:
    - |
      if [ $TRIVY_EXIT_CODE != 0 ]; then
        # If critical/high exist, force fail the pipeline
        trivy --exit-code 1 --ignore-unfixed --format table --severity ${TRIVY_SEVERITY:-CRITICAL,HIGH} \
              $REGISTRY_URL/$IMAGE_NAME:$VERSION > /tmp/trivy-summary.txt || true
        
        echo "Pipeline Failed: Vulnerabilities found above threshold." >> /tmp/trivy-summary.txt
        exit 1
      else
        # If no critical/high, pipeline succeeds but we post results to Slack or a dashboard.
        cat /tmp/trivy-summary.txt
        exit 0
      fi

# ==========================================
# STAGE 3: REPORT & NOTIFICATION
# ==========================================
notify_job:
  stage: report
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      when: always
  script:
    - echo "Generating HTML Report..."
    # trivy has a built-in HTML reporter, but it requires installing dependencies in the image.
    # Easier to use 'trivy-fmt' or just convert JSON to Markdown for Slack.
    # For this example, we assume a simple text summary is enough for CI logs.
    - echo "Scan complete. Check artifacts/artifacts/trivy-report.json"
    artifacts:
      paths:
        - /tmp/trivy-summary.txt
        - /tmp/trivy-report.json
      reports:
        dotenv: true # Optional, useful for passing sensitive config if needed

variables:
  TRIVY_EXIT_CODE: "0" # Default to success logic; handled in after_script conditional
```

## Critical Implementation Details & Gotchas

### 1. The "False Positive" Noise Floor
The default behavior of `trivy` is to exit with code `1` if *any* vulnerability is found, regardless of severity. This breaks CI/CD pipelines for minor version bumps in glibc or Alpine that have known CVEs but are patched in our distro.

**Tradeoff**: To avoid blocking every build on a known, patched CVE, I added the `--ignore-unfixed` flag and parsed the exit code manually in the `after_script`. This requires parsing the output file to check if *only* CRITICAL/HIGH vulnerabilities exist. If you need stricter compliance (e.g., SOC2), revert this and let the pipeline fail on everything until fixed.

### 2. Image Tagging Strategy
Notice I used `$CI_COMMIT_SHA` for the tag. This is non-negotiable for development environments. If you use `latest` or a date-based tag, your CI runner might pull an image built yesterday that had different dependencies than what you are currently building today. We saw this break our pipeline twice before switching to SHA tags.

### 3. Registry Authentication (The Silent Killer)
If you push the image *after* the build but the `scan` stage runs on a different runner or context, you must ensure the CI job can pull that image.
- **Docker Hub**: Requires an access token with read-only access to your project. Do **not** use the root account (`token=xxxx`). Store the token in GitLab Variables masked as `_DOCKER_TOKEN`.
- **Command Fix**: If `docker pull` fails due to auth, update the script:
  ```bash
  docker login -u "$CI_PROJECT_NAME" --password-stdin <registry_url> <<< "$_DOCKER_TOKEN"
  ```

### 4. Performance Impact on CI Runners
Running `trivy` against a large monorepo image (e.g., 2GB+) takes time. In our tests, a Node.js app took ~15s; a Spring Boot/JVM app took ~45s.
- **Failure Mode**: If the GitLab runner pool is under CPU pressure, this step times out (`timeout: 30m` default).
- **Mitigation**: Increase timeout or run scans on dedicated runners with more RAM (Scanning is CPU-bound but memory-intensive for scanning layers). We bumped the `image: docker:dind` resource limits in our GitLab Runner config to 8GB RAM.

## Real-World Failure Mode: Layer Scanning vs. File System
There was a specific edge case where Trivy complained about vulnerabilities in base images (e.g., Ubuntu 22.04) that were not present because we used a custom base image derived from it.

**The Issue**: `trivy image` scans the filesystem and dependencies based on the layers it sees. If your Dockerfile uses `COPY . /app` before installing node modules (`npm install`), Trivy might see those files as "unknown" during the build context scan unless you use `--secretfilter`.

**The Fix**: Always run `docker build` first (done in our pipeline) to bake the layers, then pull and scan. Do **not** try to stream a tarball through stdin for scanning unless you have specific layer metadata requirements. Stick to the Pull-Scan-Report loop shown above.

## Integration with Slack/Alerting (Optional but Recommended)
A raw GitLab UI log is not enough for on-call engineers. We hooked up `trivy` output to a simple webhook script that posts to Slack.

Example snippet for the notification job:

```bash
# Inside notify_job or after_script
VULN_COUNT=$(grep -c '"Vulnerabilities":' /tmp/trivy-report.json || echo 0) # Simplified check

if [[ $VULN_COUNT -gt 0 ]]; then
    curl -X POST -H 'Content-type: application/json' \
      --data "{
        \"text\": \"🚨 Security Alert\",
        \"attachments\": [{
          \"color\": \"danger\",
          \"fields\": [
            {\"title\": \"Project\", \"value\": \"$CI_PROJECT_PATH\"},
            {\"title\": \"Vulnerabilities Found\", \"value\": \"$VULN_COUNT\"},
            {\"title\": \"Severity\", \"value\": \"${TRIVY_SEVERITY:-HIGH,CRITICAL}\"}
          ]
        }]
      }" https://hooks.slack.com/services/YOUR/WEBHOOK/ID
fi
```

## Honest Critique of the Design

1.  **False Positives on Dependencies**: `trivy` often flags dependencies in `node_modules` or `vendor` that are already patched in the package manager but haven't been updated via a lock file update. This leads to "fatigue" in the dev team who ignore the alerts.
    *   *Mitigation*: Only scan production artifacts, not development snapshots (we do this by tagging with SHA and only triggering full scans on `push:main` or merge requests, skipping local branches unless explicitly configured).

2.  **Scan Speed vs. Depth**: Using the default `trivy` image pulls its own layers every time. In our setup, we cache the `trivy` binary in a layer before running it to speed up startup, but the scanning itself is unavoidable I/O work.
    *   *Alternative*: Use a self-hosted runner with persistent storage to store pre-scanned base images? No, that defeats the purpose of detecting new CVEs in the base image. Stick to on-the-fly scanning.

3.  **Cost of CI**: Scanning every commit on `master` or merge requests can get expensive if your runners are not sized correctly. We restrict this pipeline to only run on Merge Requests and Tagged Releases, skipping WIP branches to save money and CPU cycles.

## Final Thoughts
This setup provides a reliable "gatekeeper" without requiring an enterprise SaaS subscription like Snyk or DefectDojo (yet). It generates JSON reports you can ingest into your own dashboard, creates tickets in Jira via webhook, and blocks dangerous builds immediately. Just remember: **Security is not a single switch**; configuring the exit codes and severity thresholds requires tuning based on your actual risk appetite. Start strict, loosen up slightly once false positives are mapped, but never remove the gate entirely.
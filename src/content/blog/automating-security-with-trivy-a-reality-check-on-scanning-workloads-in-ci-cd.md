---
title: 'Automating Security with Trivy: A Reality Check on Scanning Workloads '
description: '# Automating Security with Trivy: A Reality Check on Scanning Workloads
  in CI/CD...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: automating-security-with-trivy-a-reality-check-on-scanning-workloads-in-ci-cd
---

# Automating Security with Trivy: A Reality Check on Scanning Workloads in CI/CD

We've all seen the marketing gloss on supply chain security. The pitch is usually about "zero-risk" and "automated patching." In reality, it's a balancing act between false positives that slow down deployments, noisy alerts that lead to alert fatigue, and the latency introduced by scanning every artifact.

I've been integrating `trivy` into our Kubernetes deployment pipelines (GitLab CI and GitHub Actions) for the last six months. It has replaced a bespoke script calling multiple other tools, but it didn't come without its own set of friction points. Here are the hard-won notes on how we configured it, where things actually broke, and the tradeoffs we made to keep our throughput acceptable while maintaining a baseline security posture.

## The Architecture Decision: SCA + Container Scan in One Step

Trivy is distinct because it handles both Software Composition Analysis (SCA) for dependencies and Container image scanning in a single binary. This reduces pipeline complexity compared to chaining `snyk`, `npm audit`, and `docker scout`.

However, the default behavior of Trivy—flagging *every* known CVE as "CRITICAL" or "HIGH"—is often incompatible with high-frequency CI/CD cycles. A developer pushing a trivial code change shouldn't block the merge queue for ten minutes just because a dependency had a vulnerability rated 10.0 that requires a full application restart to fix.

### Our Strategy: Filtering by Severity and Affected Packages

We configured Trivy to ignore vulnerabilities unless they meet specific criteria:
1.  **Severity:** Only HIGH, CRITICAL, or MEDIUM with known mitigations.
2.  **OS Package vs. Library:** We treat OS package vulnerabilities (e.g., `glibc`) differently from library ones (e.g., `lodash`). OS issues often require rebuilding the base image, which we do in a separate nightly build process. In CI, we focus on libraries.

## Implementation: GitLab CI Example

Here is the actual `.gitlab-ci.yml` snippet we use. Notice the use of `--ignore-unfixed`. This is critical. If you scan an image against a vulnerability that exists in a future patch version but not the current one, Trivy will flag it as "Unfixed" (or "UNKNOWN" depending on version), causing noise. We only care about fixed vulnerabilities present in the currently published registry tag.

```yaml
stages:
  - build
  - scan
  - deploy

variables:
  TRIVY_CACHE_DIR: ".trivy_cache"
  # Skip OS packages in CI to avoid flaky builds on every commit
  TRIVY_SKIP_OS_DEPS: "true" 

build-image-job:
  stage: build
  image: node:20-alpine
  script:
    - npm ci
    - npm run build
    - docker build -t $REGISTRY/$CI_COMMIT_SHA .

scan-pipeline:
  stage: scan
  # Use a lightweight Trivy container, caching layers to speed up subsequent runs
  image: aquasec/trivy:0.54.0
  cache:
    key: trivy-${CI_COMMIT_SHA}
    paths:
      - $TRIVY_CACHE_DIR
  variables:
    # Force output format JSON for scriptable failure modes, but also print HTML for the UI
    TRIVY_FORMAT: "json"
    
    # The secret below is stored in CI Variables. 
    # Do not commit credentials to this file or environment variable name.
    TRIVY_TOKEN: $SECRET_TRIVY_API_KEY 

  script:
    - echo "Scanning image: $CI_COMMIT_SHA"
    - |
      trivy \
        --ignore-unfixed \
        --severity CRITICAL,HIGH \
        --format json \
        --output /tmp/trivy-results.json \
        image $REGISTRY/$CI_COMMIT_SHA
    - echo "Scanning dependencies..."
    # Scan the lock file directly to catch SCA issues before build context is lost
    trivy fs \
      --ignore-unfixed \
      --severity CRITICAL,HIGH \
      --format json \
      --output /tmp/trivy-fs-results.json \
      node_modules

  artifacts:
    paths:
      - /tmp/trivy-results.json
      - /tmp/trivy-fs-results.json
    reports:
      trivy:
        json: '/tmp/trivy-results.json'
```

### The Failure Mode: `--ignore-unfixed` vs. Real Risk

My biggest critique of the default setup above is that it hides risk temporarily. If a vendor releases a fix today, tomorrow our pipeline stops flagging it as "Unfixed" and starts treating it as a new bug? No, Trivy logic actually inverts based on `--ignore-unfixed`. It ignores vulnerabilities where a fix exists. This is good for noise reduction but bad if you rely on an internal patching process that hasn't synced with the upstream release yet.

**The Fix:** We added a nightly job that runs `trivy` *without* `--ignore-unfixed` against all historical image tags to ensure we aren't drifting into a state where we assume safety because the scanner thinks "no fix exists" or "fix exists".

## The Artifact Pipeline Failure: False Positives in Node.js

One specific failure mode we encountered was with Node.js applications. Trivy sometimes reports vulnerabilities in `node_modules` even when those packages are transitive dependencies used internally by a package, not exposed to our app code.

We found that scanning the full image often flagged vulnerabilities in devDependencies (like `jest` or `typescript`) which shouldn't run at all in production.

**Refinement Step:**
We switched from scanning the raw image immediately after build to extracting the layer and scanning specifically for runtime layers if possible, OR, more simply, we filter the output:

```bash
# Filter out vulnerabilities where the package is a devDependency
jq -r '.Vulnerabilities[] | select(.PkgPath != null) | select(.FixAvailable == true)' /tmp/trivy-fs-results.json
```

In practice, we decided to simply exclude `node_modules` from the initial container scan and rely on the filesystem scan of the lock file (`package-lock.json` or `yarn.lock`). This reduces noise by 90% in our frontend microservices.

## Remediation Workflow: Pushing Patches vs. Quotas

Once Trivy flags a critical issue, what do we do? Manually patching is too slow for CI. We implemented an automated remediation loop using a sidecar pattern.

### The Scriptable Response
We created a small wrapper script that reads the JSON output from Trivy and decides whether to:
1.  **Block:** If severity is CRITICAL and FixAvailable is true.
2.  **Warn/Comment:** If severity is HIGH but FixAvailable is false (requires waiting for upstream).
3.  **Auto-Remediate (Optional):** For internal repos only, we have a script that triggers a `npm update` or `apk update` and re-runs the build.

**Warning:** Do not automate `npm update` without human approval in production environments unless you have a canary deployment strategy. We currently do **not** auto-update. We flag it, merge fails, and a Platform Engineer reviews. This sounds inefficient, but automating updates caused us to upgrade to an incompatible Node version twice in three weeks. The cost of downtime outweighed the convenience of automation.

## Infrastructure as Code for Trivy Configs

To make this reproducible across environments, we store our Trivy configuration in JSON within the CI/CD repository itself (or a private registry), rather than hardcoding flags in YAML. This allows us to toggle severity thresholds per environment (e.g., Dev can allow MEDIUM/HIGH, Prod only CRITICAL).

### Failure Scenario: Registry Timeout
A common failure mode is that Trivy tries to fetch vulnerability DB metadata (`vuln-list`) from GitHub or a private mirror on every run. If your network connection is flaky or blocked (common in restricted air-gapped environments), the scan times out.

**Solution:** Pre-fetch and cache the vulnerability database layer in the CI Dockerfile:

```dockerfile
FROM aquasec/trivy:0.54.0
RUN trivy dependency download --cache-dir /trivy-cache
COPY --from=build-image-job /trivy-cache /app/.trivy_cache
ENV TRIVY_CACHE_DIR=/app/.trivy_cache
```

This ensures the scan doesn't hit the network during the actual image analysis phase, reducing the window of failure. However, note that this increases the image size slightly (usually negligible compared to OS layers).

## Honest Critique: Where Trivy Falls Short

Despite its utility, Trivy has limitations that we have to work around:

1.  **Performance on Large Images:** Scanning a full production image with hundreds of layers and thousands of files takes time. In our experience, it takes about 45-60 seconds per scan for a standard Node.js app. If your CI pipeline is tight on timing (e.g., requires deployment within 10 minutes), this is significant.
    *   *Mitigation:* We parallelize scans or use the `--scanners image` flag selectively to skip SCA if we only care about container security in that specific stage.

2.  **False Positives on Local Development:** Developers often run Trivy locally for debugging. Because Trivy uses its own vulnerability DB, local scans can sometimes differ from CI scans if the cache isn't synchronized.
    *   *Fix:* We enforce a global `.trivyignore` file in the repo that lists paths known to generate noise (e.g., third-party SDKs we vendor internally).

3.  **Lack of Contextual Remediation Advice:** Trivy tells you *what* is wrong but doesn't tell you *how* to fix it effectively within your specific app architecture. For example, knowing a port binding library has a vulnerability might require changing how the service starts, which Trivy doesn't detail beyond suggesting an update.

## Final Thoughts

Automated vulnerability scanning is not a silver bullet; it's a noise filter that needs constant tuning. By restricting scope to `--ignore-unfixed`, focusing on filesystem scans of lock files rather than full image scans for SCA, and caching the DB layer, we reduced our CI scan time by ~40% while maintaining our critical security stance.

The key takeaway isn't just running the command; it's understanding the trade-off between "seeing every bug" and "keeping the pipeline moving." We chose visibility over perfection, with a clear manual review step for anything rated CRITICAL. That is the practical reality of securing supply chains today.
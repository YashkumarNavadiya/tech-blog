---
title: config-serverless-kube-vet-pipeline-synopsys
description: '### Config-Serverless-Kube-Vet-Pipeline-Synopsys: A Hardened, Event-Driven
  BOM Validation Pipeline...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: config-serverless-kube-vet-pipeline-synopsys
---

### Config-Serverless-Kube-Vet-Pipeline-Synopsys: A Hardened, Event-Driven BOM Validation Pipeline

We recently migrated our Kubernetes manifest validation from a cron-based GitHub Action to an event-driven serverless architecture using the Synopsys Security Center (SSC) API. The goal was simple: eliminate false positives caused by stale scans and reduce cloud provider costs when no PRs are open. It is now a "hot path" integration that triggers only on Git events.

Here is the breakdown of how we architected this, the exact implementation details, where the config gets tightrope-walking, and why we killed our initial Lambda-based approach in favor of Knative for this specific use case.

### Architecture Overview

The pipeline consists of three distinct stages:
1.  **Ingestion**: A GitHub Webhook listener that parses pull requests and merges branch configurations into a single `Kustomize` context.
2.  **Vet**: The core validation step where we invoke Synopsys SSC via HTTP to scan the aggregated configuration against our private Bill of Materials (BoM).
3.  **Reporting**: A post-processing step that maps Synopsys findings back to specific Kubernetes manifests, files, and line numbers, pushing results to GitHub Checks or Slack.

**Why Serverless?**
We initially tried AWS Lambda. The cold start latency for large clusters (>500 namespaces) was inconsistent (~4s). More importantly, we hit the 15-minute timeout wall during network calls to the Synopsys backend when proxying through a corporate VPC endpoint. We switched to Knative Serving (via Cloud Run or GKE Autopilot) because it scales from zero while maintaining deterministic cold starts and offering flexible request timeouts.

### Implementation Details

#### 1. The Ingestion Layer: Webhook & Kustomize Aggregation

We use a lightweight serverless function (e.g., Cloud Run service) to handle the webhook. We do not scan every push; we only scan when a PR is opened, synchronized, or rebased.

**Deployment Config (Knative YAML excerpt):**
```yaml
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: kube-vet-ingester
spec:
  runLatest:
    configuration:
      revisionTemplate:
        spec:
          containers:
            - image: gcr.io/my-project/kube-vet-ingester:v2.4.0
              env:
                - name: SSC_API_URL
                  value: "https://api.synopsys.com/v2/" # Redact real instance
                - name: SSC_AUTH_TOKEN
                  valueFrom:
                    secretKeyRef:
                      name: synopsys-creds
                      key: api_token
              resources:
                requests:
                  memory: "1Gi" # Need enough RAM for Kustomize merging logic
                  cpu: "500m"
```

**The Handler Logic (Simplified Go/Python snippet):**
When the webhook fires, the handler performs two critical steps before calling SSC:
1.  **Kustomize Context Assembly**: It fetches all source files referenced in the `base` and `overlays` directories defined in the PR description or branch diff. We concatenate these into a temporary directory structure expected by Kustomize.
2.  **BoM Filtering**: If the organization is massive, we filter the SSC request to only include images listed in the `overlays/*/images.yaml`. Sending the entire image registry list to Synopsys for every PR is wasteful and expensive.

#### 2. The Core Validation: Calling the Synopsys API

We do not run the Synopsys agent inside the serverless container (security noise, credential management nightmare). Instead, we act as a thin client calling the SSC REST API `GET /scan` endpoint.

**Critical Config Tradeoff:**
The SSC API requires a Bearer token. This token must be scoped to read-only for scanning. However, Synopsys enforces rate limiting based on IP address if using basic auth or poorly scoped tokens. We implemented an exponential backoff strategy in our ingestion layer. If the API returns `429`, we wait 60s, retry, and log the incident.

**Sample curl invocation (embedded in function):**
```bash
RESPONSE=$(curl -X POST "${SSC_API_URL}/scan" \
  -H "Authorization: Bearer ${SSC_AUTH_TOKEN}" \
  -H "Content-Type: application/json" \
  -d @- <<EOF
{
  "projectName": "k8s-prod-cluster",
  "artifactType": "KUSTOMIZE",
  "artifacts": [
    {
      "path": "./merged-context",
      "type": "DIRECTORY"
    }
  ],
  "scanOptions": {
    "severityLevels": ["CRITICAL", "HIGH", "MEDIUM"], 
    "ignoreFindings": ["VULN-12345-stable-library"]
  }
}
EOF
)
```

*Note: In production, we resolved the issue of passing large Kustomize contexts by packaging them into a tarball, uploading it to our internal S3 bucket with presigned URLs, and passing the URL to Synopsys. Direct directory scanning hit payload limits on some proxy configurations.*

#### 3. Failure Modes and Mitigations

This is where the "perfect" design breaks in reality.

**Failure Mode A: Network Flakiness (The Corporate Proxy Issue)**
If you are running this behind a corporate proxy, DNS resolution for `synopsys.com` can fail intermittently, or TLS handshakes can time out if the proxy SSL cert bundle is outdated.
*   *Symptom*: Function exits with `502 Bad Gateway` or hangs indefinitely.
*   *Fix*: Pin the HTTPS SNI (Server Name Indication) and verify the CA bundle inside the container explicitly against a known-good snapshot of the corporate trust store. We added a health check endpoint that retries DNS resolution 3 times before failing fast.

**Failure Mode B: Kustomize Context Mismatches**
Our aggregation logic assumes file paths are relative to the root of the Git repo. If a PR modifies a `kustomization.yaml` that references a base directory via a relative path (e.g., `../secrets/base`), but the webhook payload only includes files *inside* the PR branch, Kustomize fails to locate the base.
*   *Symptom*: `error: no kind "ConfigMap" is defined for token "..."` or missing CRDs.
*   *Fix*: We implemented a pre-flight check that runs `kustomize build <path>` with `--load-restrictor LoadRestrictionNone` (dangerous but necessary) and validates the generated YAML structure before passing it to Synopsys. If validation fails, we abort the scan to save quota.

**Failure Mode C: False Positives from Dependency Updates**
Synopsys is aggressive. Updating a library version in your base `Dockerfile` might flag an old vulnerability as "still present" because the scanner hasn't indexed the new CVE DB yet, or it flags a dependency of the *new* image that wasn't analyzed because it was built dynamically.
*   *Symptom*: High volume of `MEDIUM` severity alerts for libraries like `log4j` or `openssl` immediately after an update.
*   *Mitigation*: We configure the SSC API request to ignore findings if the associated package hash (SHA256) matches a known "fixed" version in our private exception list. This requires maintaining a local CSV mapping `package:version -> safe_status`.

### Cost Analysis and Optimization

Running a dedicated Jenkins agent or GitHub Actions runner for every PR is inefficient.
*   **Old Model**: 4x GitHub runners running Cron jobs + manual triggers = High idle cost + noise.
*   **New Model**: Knative serverless scales to zero. We only pay when a webhook fires and the SSC scan completes (approx. 120 seconds).

However, the cost of *data egress* from Synopsys can spike if you are retrieving full report details for every PR. The API allows streaming JSON results. We stream this directly into our Postgres DB rather than buffering to disk. This keeps memory usage low and avoids cold starts associated with heavy file I/O.

### Honest Critique of the Design

Despite the gains, this architecture has drawbacks:
1.  **Latency Sensitivity**: The total time-to-feedback for a PR author is now tied to Synopsys' external API latency. If their backend is degraded (rare but happens), our pipeline hangs. We added a timeout of 2 minutes; anything beyond that marks the check as "in-progress" manually or fails with a user-facing message explaining network issues.
2.  **Statelessness Limitations**: Since the function is stateless, we cannot easily persist intermediate Kustomize build artifacts if the function crashes mid-build. We rely on Git for storage of the manifests, which is fine, but means we can't do "incremental diffs" efficiently without re-scanning everything from the base context every time.
3.  **Privilege Escalation Risk**: If an attacker compromises a branch and adds malicious `kustomization.yaml` files referencing internal secrets or running as root, our aggregator blindly passes them to Synopsys for scanning. While Synopsys will flag them, we need a strict allowlist of allowed Git branches/paths in our aggregation logic. We now reject any k8s manifests that don't match a whitelist regex pattern in the filename or namespace field before even attempting a Kustomize build.

### Conclusion

Migrating to a serverless, event-driven pipeline for BOM validation significantly reduced noise and cost compared to cron-based scanning. The key was decoupling the ingestion logic from the heavy lifting of the Synopsys API call and carefully managing the network topology around corporate proxies.

If you are building this, start with Cloud Run or GKE Autopilot, pin your SSL certificates, and implement aggressive rate-limiting retries before writing a single line of complex scanning code. The complexity lives in the plumbing (Kustomize + Network), not the scanning logic itself.
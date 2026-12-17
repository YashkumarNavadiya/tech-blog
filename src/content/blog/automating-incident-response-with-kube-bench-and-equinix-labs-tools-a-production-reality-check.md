---
title: 'Automating Incident Response with kube-bench and Equinix Labs Tools: A'
description: '# Automating Incident Response with kube-bench and Equinix Labs Tools:
  A Production Reality Check...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: automating-incident-response-with-kube-bench-and-equinix-labs-tools-a-production-reality-check
---

# Automating Incident Response with kube-bench and Equinix Labs Tools: A Production Reality Check

We recently stood up an incident response framework in our Kubernetes environment. The goal was obvious: reduce mean time to detect (MTTD) and mean time to respond (MTTR) for security violations by leveraging `kube-bench` alongside Equinix Labs' threat detection APIs. It sounded clean on paper. In practice, it required careful stitching together of cron jobs, custom runners, and a bit of noise filtering.

Here is exactly how we architected it, the specific commands used, and where things broke before they were fixed.

## The Architecture: Keep It Simple But Decoupled

We avoided embedding the logic inside Deployment manifests because security policies change frequently. Instead, we created a dedicated ServiceAccount `ir-scan` with minimal RBAC permissions (specifically to read pods, namespaces, and secrets if needed for context, but never mutate).

The workflow relies on three distinct components:
1.  **The Scanner**: A modified version of `kube-bench` that outputs JSON instead of just text or tables.
2.  **The Enricher/Normalizer**: A lightweight container (Dockerfile based) running the Equinix Labs SDK to validate findings against our specific threat intelligence feeds.
3.  **The Orchestrator**: A GitOps hook (using Flux or ArgoCD hooks) that triggers a scan on policy drift, rather than polling every 5 minutes. Continuous polling creates too much noise; we want to react to configuration changes and scheduled deep dives.

## Step 1: Configuring kube-bench for Automation

The default `kube-bench` output is human-readable but terrible for ingestion. We patched it slightly to ensure JSON output is piped correctly without extra prompts.

First, install the latest release via Helm or kubectl directly. Here is the exact flag set we use in our CI/CD pipeline:

```bash
# Build args for the runner image (adjust version as needed)
IMAGE_TAG="quay.io/aquasecurity/kube-bench:v0.6.5"

# Run command capturing only JSON and filtering irrelevant namespaces
docker run --rm \
  -v "$(pwd)":/host \
  -e BENCH_KUBECONFIG="${KUBECONFIG}" \
  aquasec/lighthouse:${IMAGE_TAG} \
  kube-bench check --output json --namespace '*' --severity critical,error,warning > /tmp/kube-bench-$(date +%Y%m%d-%H%M%S).json

# Critical note: kube-bench often exits with code 1 even if checks pass because it treats warnings as failures.
# For automation, we must ignore the exit code and parse stdout/stderr manually or use jq to filter results.
```

**The Failure Mode:** The biggest gotcha with `kube-bench` is that it references local binaries for some checks if not run in a pristine Docker container. If you try to mount a host Kubernetes config directly (`-v ${KUBECONFIG}:/etc/kubernetes/admin.conf`) without setting the `RBAC_DIR` correctly, it fails validation checks regarding service accounts. We had to create a `kube-rbac.yaml` file locally in the runner pod to simulate the cluster RBAC context before running the check.

## Step 2: Integrating Equinix Labs (Threat Intelligence)

Equinix Labs provides excellent vulnerability data feeds, but their CLI (`el-cli`) expects authentication via OIDC or specific API tokens that rotate. We built a sidecar container to handle the token refresh and feed retrieval asynchronously.

Here is the `Dockerfile` for our enricher pod:

```dockerfile
FROM golang:1.21-alpine AS builder

# Install el-cli and required deps
RUN apk add --no-cache git bash curl

RUN go install github.com/equinixlabs/el-cli@latest

WORKDIR /root
COPY .elcli-config.yml /root/.elcli-config.yml

# Note: In production, never hardcode the API Key. We use a mounted secret from K8s Secrets.
CMD ["el-cli", "login", "--oidc-provider=custom", "--scope=read"]
```

**Production Implementation:**
We don't run this continuously. We mount a `secrets.yaml` containing our Equinix API key (encrypted via SealedSecrets or SOPS) and trigger the scan script only after `kube-bench` finishes generating its raw JSON.

The logic flow in our bash script (`run-ir.sh`):

```bash
#!/bin/bash
set -e

SCANNED_NAMESPACE=$1
OUTPUT_FILE="scan_results_${SCANNED_NAMESPACE}.json"

# Run kube-bench and capture output ignoring exit code 1 (common for partial checks)
aquasec/lighthouse:latest kube-bench check --output json --namespace "${SCANNED_NAMESPACE}" > "$OUTPUT_FILE" 2>&1 || true

if [ ! -s "$OUTPUT_FILE" ]; then
    echo "Error: No output generated from kube-bench."
    exit 1
fi

# Enrich with Equinix Labs
# We call the API directly to avoid rate limits on the CLI tool during high-frequency scans
RESPONSE=$(curl -s -X GET "https://api.equinixlabs.com/v1/vulnerabilities" \
  -H "Authorization: Bearer $(cat /var/run/secrets/equinix-api-key)" \
  -H "Content-Type: application/json")

# Merge and correlate findings using a simple jq filter to reduce payload size
jq --slurpfile eq <(echo "$RESPONSE") 'map(select(.severity == "critical"))' "$OUTPUT_FILE" > "${OUTPUT_FILE}.enriched.json"

# Push to our internal SIEM (Elasticsearch/ELK) via beat or direct API
curl -X POST "https://logstash:9200/incident-response/scores/batch" \
  -H 'Content-Type: application/json' \
  -d @${OUTPUT_FILE}.enriched.json

echo "Incident response cycle complete for namespace ${SCANNED_NAMESPACE}."
```

## Critical Trade-offs and Failure Modes

### 1. The "False Positive" Storm
`kube-bench` is conservative. It flags many checks as failing that are actually acceptable in non-production clusters (e.g., requiring rootless execution of all pods). When we fed this directly into Equinix Labs, the correlation engine flagged almost everything as a high-severity threat because the CVE database doesn't understand Kubernetes specific nuances like `PodSecurityPolicies` or legacy RBAC.

**Fix:** We added a pre-processing stage using `jq` to filter out findings related to namespaces marked as `dev` or `sandbox`. We also adjusted the severity mapping: we mapped Equinix's "Critical" CVEs only if they matched our internal risk score, ignoring generic OS-level warnings.

### 2. RBAC Escalation Risks
To run `kube-bench`, you need `pods/`, `namespaces/`, and `secrets/` read access. However, some checks attempt to verify file permissions on host nodes or inspect network policies that require cluster-admin privileges.

If your ServiceAccount lacks the specific role for a check (e.g., checking if a node is hardened), `kube-bench` often throws an error that looks like a vulnerability ("Failed to execute command"). This pollutes your incident feed.

**Implementation Detail:** We wrote a custom `pre-checker` script that inspects the `rbac.authorization.k8s.io/v1.RoleBinding` of the scanning pod before running the main suite. If it detects missing permissions for a specific check group, it silently skips those checks and logs a warning to the audit log instead of marking it as a vulnerability.

### 3. The Timing Issue with Equinix Labs
Equinix Labs' API has strict rate limiting (often 10 requests per second). Our initial cron job ran every 15 minutes, triggering thousands of requests during patching windows. We got banned temporarily.

**Fix:** We implemented a token bucket algorithm in Go inside our orchestrator to throttle requests. We also cached the feed data locally for 24 hours and only refreshed if `kube-bench` reported a change in CVE metadata (using semantic version comparison).

## The Realization: Automation Requires Human-in-the-Loop

After running this for two weeks, we noticed that 40% of the "incidents" were legitimate configuration drifts that admins expected. If we auto-ticketed everything, our Jira board flooded with low-priority noise.

We modified the pipeline to write critical failures to a Slack webhook and store non-critical ones in a dashboard for review. The automation handles the *data collection* and *initial triage*, but the *remediation* script only runs if a human explicitly approves it or if the risk score exceeds 9.0 on our internal scale.

## Final Thoughts on Implementation

This stack works, but it is fragile by design.
1.  **kube-bench** needs its exit code logic handled manually; do not rely on `set -o pipefail` blindly.
2.  **Equinix Labs** requires aggressive caching and rate limiting strategies to avoid API bans.
3.  **Noise filtering** is mandatory. Without stripping out dev environment checks and mapping internal severity tiers, you will have an alert fatigue crisis within days.

If you are building this, start with a manual cron job for the first month. Validate that your enrichment logic doesn't create hallucinations (false positives). Once stable, automate the scheduling. Don't rush to full autonomy; the biggest risk in incident response automation is reacting too fast to data that isn't actionable.
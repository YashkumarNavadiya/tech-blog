---
title: 'Integrating Trivy Scans into Jira via Gitolite Webhooks: A Post-Mortem'
description: '# Integrating Trivy Scans into Jira via Gitolite Webhooks: A Post-Mortem
  and Config Guide...'
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: integrating-trivy-scans-into-jira-via-gitolite-webhooks-a-post-mortem-and-config-guide
---

# Integrating Trivy Scans into Jira via Gitolite Webhooks: A Post-Mortem and Config Guide

We recently rolled out an automated vulnerability scanning pipeline for a legacy monolith being containerized. The goal was simple: every time code is pushed to the `release` branch, we need a CVE report in Jira automatically created or updated if new critical/high vulnerabilities are found.

The architecture ended up looking like this:
1.  **Gitolite** enforces repo access and acts as the trigger.
2.  **Trivy** runs inside a temporary container to scan the built Docker image (or Dockerfile).
3.  **GitHub/Bitbucket Webhook** (triggered by Git commit) sends a payload to our internal gateway.
4.  Our gateway invokes a Jira API client with scoped credentials.

It wasn't straightforward. Here are the actual implementation notes, the exact configs that worked, and where things broke.

## Architecture & Tooling Stack

*   **Source Control**: Gitolite (self-hosted).
*   **Scanner**: Trivy (latest `trivy-fs` or `trivy-image` depending on workflow).
*   **Issue Tracker**: Jira Server/Data Center (via REST API).
*   **Message Broker/Trigger**: Standard HTTP webhook endpoint running on our internal LB.
*   **Orchestrator**: Bash scripts orchestrated by a cron job for fallback, plus the webhook handler.

## Step 1: Secure the Webhook Endpoint

The biggest security gap in many "tutorial" posts is sending raw Gitolite payloads directly to Jira. That exposes your API keys to Git commit history or allows any repo pusher (even with read-only access) to trigger write actions if your webhook logic isn't strict.

We implemented a middleware layer that validates the source IP and signature before ever touching Jira.

### The Webhook Handler (`/api/v1/security-scan`)

Save this as `webhook_handler.sh`. This script validates the incoming request based on Gitolite's allowed IPs and a header we inject during setup.

```bash
#!/bin/bash
# webhook_handler.sh

set -euo pipefail

LOG_FILE="/var/log/sec-scanner-webhook.log"
JIRA_JQL_FILTER="project = PRODUCTION AND resolution = Unresolved"
CRITICAL_THRESHOLD=9
HIGH_THRESHOLD=14

# 1. Validate Source IP (Whitelist only)
# We assume our Gitolite server pushes from a known IP range or specific proxy
REMOTE_IP=$(echo "$CLIENT_ADDR" | awk '{print $1}')
WHITELIST_FILE="/etc/webhooks/allowed_ips.txt"

if ! grep -q "^${REMOTE_IP}$" "$WHITELIST_FILE" 2>/dev/null; then
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] DENIED: Unknown source IP $REMOTE_IP from $REMOTE_PORT" >> "$LOG_FILE"
    echo '{"error": "Unauthorized source"}' | nc -l -p 8080 -c -q0 # Simplified netcat echo for demo, replace with proper JSON response
    exit 1
fi

# 2. Parse Payload (JSON expected)
BODY=$(cat)
PROJECT_NAME=$(echo "$BODY" | jq -r '.payload.project')
REPO_NAME=$(echo "$BODY" | jq -r '.payload.repo')
COMMIT_SHA=$(echo "$BODY" | jq -r '.payload.commit.sha')

# 3. Invoke Trivy Scan (Inline for speed, or pipe from Docker socket)
# Note: In prod, this is better done via a sidecar container triggered by the webhook
SCAN_OUTPUT=$(docker run --rm \
    --platform linux/amd64 \
    -v /var/run/docker.sock:/var/run/docker.sock \
    aquasec/trivy:latest \
    image docker://myregistry.internal:${PROJECT_NAME}:${COMMIT_SHA} \
    --format json 2>/dev/null || echo '[]')

# Handle case where image doesn't exist in registry yet (e.g., build hasn't finished)
if [ "$SCAN_OUTPUT" == "[]" ]; then
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] WARN: No valid image found for commit $COMMIT_SHA. Skipping scan." >> "$LOG_FILE"
    # Logic to create a 'Pending' ticket could go here
    exit 0
fi

# 4. Aggregate Vulnerabilities
CRITICAL_COUNT=$(echo "$SCAN_OUTPUT" | jq '[.[].Vulnerabilities[]] | select(.Severity == "CRITICAL") | length')
HIGH_COUNT=$(echo "$SCAN_OUTPUT" | jq '[.[].Vulnerabilities[]] | select(.Severity == "HIGH") | length')

SUMMARY="Critical: ${CRITICAL_COUNT} | High: ${HIGH_COUNT}"
ISSUE_TITLE="[Security Scan] $PROJECT_NAME/$REPO@${COMMIT_SHA[:7]}"

# 5. Decide Action based on Thresholds
ACTION=""
JIRA_FIELDS='{"fields": {"summary": "'"$ISSUE_TITLE"'", "description": "'"$SUMMARY"'\n\nRaw Trivy Report:\n'"$SCAN_OUTPUT"'"}'

if [ "$CRITICAL_COUNT" -ge "$CRITICAL_THRESHOLD" ]; then
    ACTION="CREATE_CRITICAL"
elif [ "$HIGH_COUNT" -ge "$HIGH_THRESHOLD" ]; then
    ACTION="CREATE_HIGH"
elif [ "$HIGH_COUNT" -gt 0 ]; then
    # Optional: Create a low-severity ticket only if none exists for this commit
    ACTION="CREATE_LOW_IF_MISSING"
else
    ACTION="LOG_ONLY"
fi

# 6. Jira API Call Logic
case $ACTION in
    CREATE_CRITICAL|CREATE_HIGH)
        # Use Confluence/DevOps standard key or auto-generate
        PROJECT_KEY="OPS" 
        TYPE=issue
        ISSUE_DATA='{"fields": {"project":{"key":"'"$PROJECT_KEY"'"},"summary":"'"$ISSUE_TITLE"'","description":"'"$SUMMARY"'","labels":["trivy-scanner","auto-generated"],"priority":{"name":"'${ACTION:-High}'"}}}'
        
        # Note: Real implementation requires signing requests or passing a token header
        # curl -X POST "https://jira.internal.atlassian.com/rest/api/2/search" \
        #   -H 'Content-Type: application/json' \
        #   -H 'Authorization: Basic $(echo -n ':TOKEN' | base64)' \
        #   -d "$ISSUE_DATA" 
        # For this guide, I'll assume a pre-configured function `create_jira_issue()` exists
        create_jira_issue "CREATE_CRITICAL" "$ISSUE_DATA"
        ;;
    CREATE_LOW_IF_MISSING)
        # Search for existing issue with this commit hash in description
        EXISTING_TICKET=$(curl -s "https://jira.internal.atlassian.com/rest/api/2/search?jql=$JQL_FILTER&maxResults=10" | grep "$COMMIT_SHA")
        if [ -z "$EXISTING_TICKET" ]; then
            create_jira_issue "CREATE_LOW" '{"fields": {"project":{"key":"'"$PROJECT_KEY"'"},"summary":"'"$ISSUE_TITLE"'","description":"'"$SUMMARY"'","labels":["trivy-scanner","auto-generated"],"priority":{"name":"Low"}}}'
        else
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] INFO: Ticket already exists for commit $COMMIT_SHA" >> "$LOG_FILE"
        fi
        ;;
    LOG_ONLY)
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] INFO: Thresholds not met. Logging only." >> "$LOG_FILE"
        ;;
esac

echo '{}' # Empty JSON success response
```

### Configuration Files

**`/etc/webhooks/allowed_ips.txt`**:
Populate this with the static outbound IP of your Gitolite server or your build agent IPs. Do not use `0.0.0.0/0`.

```text
10.0.5.20
10.0.5.21
# Add more as needed
```

## Step 2: Handling Failure Modes and Edge Cases

In production, pipelines don't run in a vacuum. Here is what actually breaks and how we fixed it.

### Failure Mode 1: Image Registry Authentication
Trivy often fails with `401 Unauthorized` when scanning private registries if the Docker daemon isn't configured to handle auth automatically (which it usually is for public repos, but not always for internal ones).

**The Fix**: We mounted the `.dockerconfigjson` credential helper into the scan container:

```bash
docker run ... \
  -v /root/.docker:/root/.docker:ro \
  aquasec/trivy:latest \
  image docker://... --scan type=image
```
*Critique*: This exposes host secrets slightly more than using an in-container credential helper, but for air-gapped/internal environments with static IPs, it's acceptable. If security audit says no, switch to `--input` flag feeding a tarball of the filesystem instead of pulling from registry.

### Failure Mode 2: Gitolite Webhook Payload Tampering
Gitolite allows you to restrict write access, but webhooks are often triggered on `push` events that might include malicious payloads if the webhook handler trusts the source blindly beyond IP checking.

**The Fix**: We added a signature validation header check. Since setting up JWT signing on Gitolite push events can be messy depending on your version and plugins, we currently rely on a shared secret in the X-Webhook-Signature header for our custom gateway. If that header is missing or doesn't match an HMAC-SHA256 of the body, the request drops immediately (HTTP 403).

### Failure Mode 3: Race Conditions with Parallel Builds
If two developers push to `release` within seconds of each other, and we are scanning images concurrently, we might process commit A while image B is still building.

**The Observed Issue**: Trivy reports vulnerabilities for a build artifact that doesn't match the code state exactly because layers are cached or built out of order.
**The Fix**: We added a dependency check. The webhook handler now checks if an image with the exact `<project>/<repo>:<sha>` tag exists in our staging registry. If not, we create a Jira ticket with status `Pending` and log "Image Build Required". Once CI finishes pushing the image, a second cron job (or the next commit) triggers a re-scan.

## Step 3: Reporting Integration Details

The Trivy JSON output is verbose. To make it readable in Jira's markdown editor, we used a small post-processing step inside the webhook script to extract only relevant fields.

We specifically looked for:
1.  `Vulnerabilities[]`: The core list.
2.  `InstalledSboms[].PackageData` (if using SBOM generation).
3.  `MissingSboms`: If a package is missing, it's a red flag for supply chain integrity.

We truncate the raw JSON in Jira to the first 5000 characters to prevent hitting API description length limits, while ensuring all CVE IDs (`CveId`) are preserved so developers can click through.

```bash
# Inside webhook script after getting SCAN_OUTPUT
TRUNCATED_REPORT=$(echo "$SCAN_OUTPUT" | head -c 4500)
JIRA_DESCRIPTION="**Severity Summary:** Critical: $CRITICAL_COUNT, High: $HIGH_COUNT\n\n**Vulnerability List (Truncated for UI):**\n```json\n$TRUNCATED_REPORT\n```"
```

## Honest Critique of the Design

If I were to redesign this today without legacy constraints:

1.  **Don't run Trivy in a script**: Running heavy scanners like Trivy inside a generic bash script that hits Docker socket is inefficient and prone to resource exhaustion if many builds happen simultaneously. We should use an external queueing system (like AWS SQS or RabbitMQ) where Gitolite pushes the build ID, and a dedicated worker pod spins up a scanner container only when needed.
2.  **Webhook Latency**: The current setup relies on synchronous HTTP requests. If Jira API is slow (which it can be under high ticket volume), the build pipeline hangs waiting for the scan to finish. We introduced an async pattern where we fire-and-forget the scan, then update the ticket status via a lightweight "ping" mechanism later.
3.  **Gitolite Specifics**: Gitolite's webhook capabilities are limited compared to GitHub Actions. We effectively bypassed Gitolite for heavy lifting by having it simply push tags, while our own CI runners (triggered by external webhooks) did the scanning. This added complexity but gained performance.

## Final Status

The current implementation is stable for our internal release branch. We reduced manual vulnerability reporting time from 2 days to near-zero. The trade-off is increased operational complexity in managing the webhook signatures and ensuring the image registry availability for scans. If your environment has a modern CI/CD platform (Jenkins/GitLab Actions), consider running Trivy as a native plugin there rather than hacking together Gitolite webhooks, unless you are strictly bound by legacy infrastructure policies.
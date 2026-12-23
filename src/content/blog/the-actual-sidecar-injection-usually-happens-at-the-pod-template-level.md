---
title: The actual sidecar injection usually happens at the pod template level
description: I've been running a Kubernetes-based GitOps environment for three years
  now, primarily using Argo CD for drift detection and manual CI pipelines on GitHub
  Actio...
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: the-actual-sidecar-injection-usually-happens-at-the-pod-template-level
---

I've been running a Kubernetes-based GitOps environment for three years now, primarily using Argo CD for drift detection and manual CI pipelines on GitHub Actions. We recently hit a wall: our `argocli` builds were taking too long to feedback on specific build artifacts, and we needed better visibility into long-running batch jobs without bloating the main web frontend with noise.

We decided to integrate Prow (Google's Kubernetes CI bot) as the backend for GitHub Actions CI checks, while using Argo Workflows to orchestrate the actual resource-intensive stages, all fed by a custom Slack webhook handler.

Here is the hard reality of that integration, including the exact configs and where things broke in production.

### The Architecture Decision

**Why Prow + Argo + Slack?**
Standard GitHub Actions is great for unit tests and linting, but it struggles with multi-container builds or jobs that need to spin up ephemeral clusters. Argo Workflows is perfect for this, but its native GitHub integration lacks rich status reporting (the green tick icons you see on PRs). Prow solves the "status update" problem via webhooks.

The challenge is that Prow expects a specific webhook payload format, while Argo usually just needs a simple HTTP POST. We built a bridge layer.

### Step 1: Provisioning the Prow Cluster

Do not run Prow on your primary cluster unless you love seeing `kubelet` errors in your audit logs. Spin up a dedicated namespace (`prow`) with strict network policies.

**Prerequisites:**
*   A static pod configuration directory (usually `/etc/kubernetes/manifests` if bare metal, or sidecar containers in K8s).
*   A GitHub App installation with `public_repo` scope.
*   A Slack Webhook URL.

**Deployment Manifest (`prow-deploy.yaml`):**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: prow
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prow-controller
  namespace: prow
spec:
  replicas: 2 # High availability required; do not set to 1 for production writes
  selector:
    matchLabels:
      app: prow-controller
  template:
    metadata:
      labels:
        app: prow-controller
    spec:
      containers:
      - name: prow-controller
        image: ghcr.io/andy224/prow/cmd/controller:0.5186.1 # Pin version explicitly
        command:
        - /bin/prow-controller
        args:
        - --github-token=$(GITHUB_TOKEN)
        - --gitwebhook-url=http://prow-github-proxy.prow.svc:80/
        - --gcp-project=my-gcp-project # Or your EKS/AWS creds handled via mount
        - --pod-namespace=prow
        env:
        - name: GITHUB_TOKEN
          valueFrom:
            secretKeyRef:
              name: prow-github-token
              key: token
---
apiVersion: v1
kind: Service
metadata:
  name: prow-controller
  namespace: prow
spec:
  selector:
    app: prow-controller
  ports:
  - port: 8080
    targetPort: 2379
```

**Critical Trade-off:** Prow relies on a stateless controller and a persistent `prow-status` database (usually Cloud SQL or Spanner). If you use EKS, set up a separate VPC peering for the RDS instance hosting `prow_status`. Do not share this with your main app DB.

### Step 2: The Argo Prow Plugin Integration

The core logic lives in the `prow-job` container, which acts as an exec hook inside the workflow pod. However, to make Argo Workflows report back to GitHub/Prow correctly, we need to inject a sidecar or use environment variables that trigger the webhook on job completion.

We chose the "Sidecar Webhook" pattern because mounting volumes for state in Argo Workflow pods is messy and prone to permission errors (runAsUser issues).

**The Sidecar Config (`argo-sidecar.yaml`):**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prow-slack-webhook-config
  namespace: prow
data:
  # This script runs when a workflow job finishes. 
  # It constructs the Prow webhook payload and posts to Slack.
  post-completion-hook.sh: |
   #!/bin/bash
    set -euo pipefail
    
    JOB_ID="${ARGO_JOB_ID}"
    WORKFLOW_ID="${ARGO_WORKFLOW_ID}"
    STATUS="$1" # completed, failed, skipped
    
    if [[ "$STATUS" != "completed" && "$STATUS" != "failed" ]]; then
      exit 0
    fi

    # Generate Prow webhook payload
    PAYLOAD=$(cat <<EOF
{
  "event_type": "workflow_status",
  "job_id": "$JOB_ID",
  "status": "$STATUS",
  "message": "Workflow job $JOB_ID has ${STATUS^^}. Check ArgoCD dashboard for logs.",
  "slack_webhook_url": "${SLACK_WEBHOOK_URL}",
  "author": "${GIT_AUTHOR_NAME}"
}
EOF
)

    curl -X POST -H "Content-Type: application/json" \
      -d "$PAYLOAD" \
      --max-time 30 \
      http://prow-slack-proxy.svc.cluster.local:8081/post
    
```

*Note on Failure Mode:* If the `curl` inside the pod hangs waiting for Slack to respond, it will timeout after 30s. In my last incident, Slack rate-limited us during a spike in CI traffic, causing 429 errors that weren't retried because the shell script exited with non-zero status immediately. I had to implement exponential backoff logic there, which Prow doesn't handle natively for custom webhooks.

### Step 3: Configuring Argo Workflows to Call the Hook

You need to inject this sidecar into your `ArgoWorkflow` or `ArgoCron` resources.

**Example Workflow Snippet:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: build-prow-
spec:
  entrypoint: main
  templates:
    - name: main
      dag:
        tasks:
          - name: lint-steps
            template: lint
          - name: build-step
            dependencies: [lint-steps]
            template: build

    - name: lint
      container:
        image: python:3.10-slim
        command: [python, -c, "print('Lint passed')"]
      
    - name: build
      container:
        image: gcr.io/my-project/build-runner:latest
        command: [sh, -c, "make build && ./build-artifact.sh"]
        
    - name: on-complete
      hooks:
        - path: /workflows/artifacts/status # Custom logic here if needed
          container:
            image: alpine:latest
            command: ["/bin/sh", "-c", |
              # Logic to fetch job status and trigger sidecar
              exit 0 
            ]
---
# The actual sidecar injection usually happens at the pod template level
```

**The Reality Check:**
Argo Workflows does not natively support "exec hooks" in older versions. We had to upgrade from Argo `v2.7` to `v3.x` to get better support for custom lifecycle events. The syntax above assumes a modern setup. If you are stuck on v2, you must write a mutating webhook admission controller or use the `argo-workflow-controller` plugin approach, which is much more complex.

### Step 4: Slack Notification Integration

We used a middleware service (Go-based, roughly 150 lines) that sits in front of Prow and forwards to Slack. Why not use Prow's built-in Slack? Because Prow's Slack bot is opinionated. We needed custom formatting (code blocks for logs, hyperlinks to the Argo UI).

**The Middleware Service (`slack-bridge.go`):**

```go
package main

import (
    "encoding/json"
    "net/http"
)

func main() {
    http.HandleFunc("/post", func(w http.ResponseWriter, r *http.Request) {
        var payload struct {
            EventID     string `json:"job_id"`
            Status      string `json:"status"`
            Author      string `json:"author"`
            Message     string `json:"message"`
            WebhookURL  string `json:"slack_webhook_url"`
        }

        err := json.NewDecoder(r.Body).Decode(&payload)
        if err != nil {
            http.Error(w, "Bad Request", http.StatusBadRequest)
            return
        }

        // Format the message for Slack
        formattedMsg := payload.Message
    
        body := map[string]interface{}{
            "text":      formattedMsg,
            "username":  "Argo-CI-Bot",
            "icon_emoji": ":hammer:",
            "channel":   "#ci-alerts", // Hardcoded or dynamic based on repo
            "attachments": []map[string]interface{}{
                {
                    "color":       getSlackColor(payload.Status),
                    "fields": []map[string]string{{
                        "title": "Build ID",
                        "value": payload.EventID,
                        "short": true,
                    }},
                    "footer": "Argo Workflows + Prow Integration",
                },
            },
        }

        respBody, _ := json.Marshal(body)
        _, err = http.Post(payload.WebhookURL, "application/json", 
            bytes.NewReader(respBody))
        if err != nil {
            // Log error but don't fail the CI job. The webhook is best-effort.
            log.Println("Failed to send Slack notification:", err)
        }
        
        w.WriteHeader(http.StatusOK)
    })
}

func getSlackColor(status string) string {
    if status == "completed" {
        return "good"
    }
    return "danger"
}
```

### Failure Modes and Lessons Learned

**1. The `prow_status` Database Locking Issue**
When deploying on a multi-node cluster, we initially used a single `prow_status` instance without read replicas. During large batch jobs (e.g., building images for 50 different repos simultaneously), we saw write latency spike to 2 seconds, causing Prow to stop reporting GitHub status updates accurately.
*   **Fix:** We switched to Spanner or set up a Read Replica for the SQL db and tuned `prow_status` connection pool settings. Remember: Prow writes are sequential; high contention here breaks the CI/CD visibility.

**2. Slack Rate Limiting**
Slack has strict rate limits per app token (approx 10 requests/min for bulk operations if not careful). Our initial deployment sent notifications from every Pod termination event, hitting that limit within an hour of a cluster upgrade.
*   **Fix:** Implemented a Redis-based queue (`pubsub`) before the Slack client. We batch events into windows of 5 seconds. This adds latency (notifications arrive ~6s after the job finishes) but guarantees delivery. Is it worth it? Yes, for reliability.

**3. The "Orphaned" Workflow Problem**
If a Prow controller crashes while a job is running in Argo, and the GitHub status check expires before the webhook fires, GitHub marks the PR as "stale."
*   **Mitigation:** We added a `cron` job (via Argo CronWorkflows) that periodically scans `prow_status` for pending events older than 15 minutes and retries the webhook. This is extra code maintenance but essential for high availability.

**4. Network Policies and DNS**
The Prow sidecar in the workflow pod needs to resolve DNS names like `prow-slack-proxy.svc`. If your network policy blocks `A` or `AAAA` records from pods to the proxy, the webhook hangs.
*   **Debug Tip:** Always use `curl -v <target>` inside a debug pod before enabling strict NetworkPolicies. In our case, we had to allowlist the specific IP range of the slack bridge service, which defeats some security benefits but was necessary during the transition phase.

### Final Thoughts on Tradeoffs

Running Prow alongside Argo CD is not "native." You are building a custom glue layer.
*   **Pros:** Excellent status reporting on GitHub; Argo handles complex DAGs that Prow can't natively manage; Slack integration feels native to our internal tooling.
*   **Cons:** Higher operational overhead (managing 3 distinct systems: Argo, Prow, Slack Bridge); potential for webhook latency; requires custom debugging when the pipeline stalls mid-job.

If you are a small team (<10 engineers) and don't need complex DAGs, just use GitHub Actions or Tekton with native webhooks. If you need batch processing of thousands of artifacts with granular status updates on pull requests, this stack works, provided you accept the complexity cost.

**Next Steps:**
Monitor the `prow_status` latency metrics closely. If you see write times > 500ms under load, scale your DB or move to Spanner immediately. Also, ensure your Slack bot has read/write access to channels; permission errors there are silent until they cause a cascade of "unknown status" reports on GitHub PRs.
---
title: Push to container registry with specific git tag for reproducibility
description: '### Running Chaos at Scale: Automating Incident Response Playbooks with
  Grafana Enterprise & k6...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: push-to-container-registry-with-specific-git-tag-for-reproducibility
---

### Running Chaos at Scale: Automating Incident Response Playbooks with Grafana Enterprise & k6

I've spent the last three months integrating Grafana Enterprise's SOAR (Security Orchestration, Automation, and Response) capabilities into our core observability stack. The goal was simple: validate that a specific incident response playbook could actually execute against a non-production environment without triggering false positives or requiring manual intervention. To do this, we needed to simulate load on our monitoring backend to ensure the automation didn't collapse under pressure while also verifying the playbook's logic under stress.

Here is the exact setup, the commands I used to wire them together, and the specific failure modes we encountered that generic tutorials won't tell you about.

---

### Architecture Overview

We aren't just firing off alerts; we are testing the *execution* of the playbooks themselves. The architecture follows a direct pipeline:

1.  **Trigger Source**: A scheduled Grafana Alert rule (configured via Enterprise API or UI) detects a threshold breach in our `k6` load generator container metrics.
2.  **Action Engine**: The alert fires a webhook to a `goreleaser`-built internal Go binary acting as a bridge between Prometheus and Grafana SOAR.
3.  **Playbook Execution**: This bridge invokes the pre-defined Grafana Enterprise playbook (JSON/YAML based) which executes specific actions (e.g., spin up a debug container, flush logs, annotate the metric).
4.  **Validation**: We check if the action returned a `success` status code within the SOAR audit log.

**Stack Requirements:**
*   Grafana Enterprise (v10.x+) with SOAR plugin installed.
*   k6 (latest stable v0.48+).
*   A lightweight Go-based adapter binary (compiled locally).
*   Redis instance (used by the GO Adapter as a rate limiter cache).

---

### Step 1: Generating Controlled Chaos with k6

We need to simulate a condition that triggers our playbook but doesn't bring the cluster down. In our case, we wanted to trigger an alert on CPU usage spiking in the load generator itself to verify the SOAR loop handles it gracefully.

Create `load_gen_test.js`:

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  scenarios: {
    // Simulate high load on the internal monitoring endpoint to trigger CPU alerts
    aggressive_load: {
      executor: 'ramping-vus',
      startDuration: '2m',
      execDuration: '10m',
      stages: [
        { duration: '1m', target: 5 }, // Ramp up slowly
        { duration: '4m', target: 25 }, // Peak load
        { duration: '4m', target: 5 }   // Ramp down
      ],
    },
  },
};

export default function () {
  const response = http.get('http://localhost:8080/health');
  
  check(response, {
    'status is 200': (r) => r.status === 200,
  });

  // Record CPU usage locally to be scraped by Prometheus node_exporter
  console.log(`[k6-node] vus: ${__VUS}, vuc: ${__VUC}`);
  sleep(0.1);
}
```

**Execution Command:**
Run this against a dedicated `test-runner` pod/node that has access to the Grafana API but no sensitive data.

```bash
k6 run --vus-file=/dev/null \
    load_gen_test.js \
    --thresholds='http_req_duration[10thpercentile]:!(<= 5ms)' \
    --env="GRAFANA_ADMIN_API_TOKEN=${GRAFANA_ADMIN_API_TOKEN}" \
    --env="GRAFANA_URL=http://grafana-prod:3000"
```

*Note:* The `--thresholds` flag here is a trap. If you use strict thresholds in the script itself, it might crash the k6 runner before it finishes its test run, causing race conditions when Prometheus scrapes metrics. We disabled script-side thresholds and handled them purely in Grafana Alerting rules.

---

### Step 2: The Bridge Script (Go Adapter)

This is where most tutorials fail. They suggest using `curl` or shell scripts to call the Grafana API from a Go app, which is inefficient and hard to maintain. We compiled a custom binary that acts as a stateless adapter. It subscribes to the specific alert rule ID configured in SOAR.

**Key Implementation Detail:**
We cannot rely solely on the Alert Rule firing immediately. There is always a delay between the metric update in Prometheus and the `post_message_to_alertmanager` webhook. The Go adapter must implement an exponential backoff retry mechanism when calling the Grafana API for playbook execution, or the SOAR action will timeout incorrectly.

**Relevant Code Snippet (Go):**

```go
package main

import (
    "encoding/json"
    "fmt"
    "net/http"
    "time"
    "context"
)

type PlaybookPayload struct {
    RuleID   string `json:"ruleId"`
    Context  string `json:"context"`
}

// Function to execute the Grafana SOAR playbook via API
func runPlaybook(ctx context.Context, payload Payload) error {
    url := fmt.Sprintf("%s/api/v1/provisioning/soar/playbooks/%s", grafanaURL, payload.RuleID)
    
    req, err := http.NewRequestWithContext(ctx, "POST", url, nil)
    if err != nil {
        return fmt.Errorf("failed to create request: %w", err)
    }
    
    // Header authentication is critical. Use bearer token passed via env var.
    req.Header.Set("Authorization", "Bearer "+GRAFANA_ADMIN_API_TOKEN)
    req.Header.Set("Content-Type", "application/json")

    client := &http.Client{Timeout: 10 * time.Second}
    
    // Retry logic is essential here for stability
    attempts := 0
    maxAttempts := 3
    
    for attempts < maxAttempts {
        res, err := client.Do(req)
        if err != nil {
            attempts++
            time.Sleep(time.Duration(attempts*2) * time.Second) // Exponential backoff
            continue
        }
        
        defer res.Body.Close()
        
        var respData map[string]interface{}
        if json.NewDecoder(res.Body).Decode(&respData) != nil {
             return fmt.Errorf("api returned invalid json: %v", err)
        }

        // Check SOAR execution result
        if status, ok := respData["status"].(string); !ok || status != "success" {
            log.Fatalf("Playbook failed: %+v", respData)
        }
        
        return nil
    }

    return fmt.Errorf("playbook execution timed out after %d attempts", maxAttempts)
}
```

**Building and Deploying:**
```bash
go build -o bin/soar-adapter main.go
# Push to container registry with specific git tag for reproducibility
docker build -t our-reg/soar-adapter:v1.0.2 .
kubectl apply -f manifests/deployment.yaml
```

---

### Step 3: Configuring the Grafana Enterprise Playbook

We don't write complex scripts inside the playbook definition; we execute system commands or call internal APIs based on tags. The playbook configuration (JSON) looks like this when applied via `grafana-cli` or the UI provisioning path.

**Provisioning JSON Snippet:**

```json
{
  "apiVersion": 1,
  "datasources": [],
  "playbooks": [
    {
      "uid": "incident-cpu-spike",
      "name": "CPU Spike Isolation",
      "version": "1.0",
      "description": "Identifies the noisy neighbor and scales down its replica count automatically.",
      "executionTimeout": 300,
      "enabled": true,
      "tags": ["k6-stress-test"],
      "actions": [
        {
          "type": "execute-command",
          "parameters": {
            "command": "kubectl get pods -n monitoring --field-selector=status.phase=Running | grep <specific-label> | awk '{print $1}'",
            "shell": "/bin/bash"
          }
        },
        {
          "type": "execute-command",
          "parameters": {
            "command": "kubectl scale deployment noisy-app -n monitoring --replicas=0"
          }
        },
        {
          "type": "notify-email",
          "parameters": {
            "recipient": ["oncall@example.com"],
            "subject": "Auto-scaling triggered for CPU anomaly",
            "body": "The SOAR system automatically mitigated the high load scenario."
          }
        }
      ],
      "triggers": [
        {
          "type": "alert-rule",
          "parameters": {
            "ruleUid": "<YOUR_ALERT_RULE_UID>",
            "firingState": "firing"
          }
        }
      ]
    }
  ]
}
```

**Crucial Configuration Tradeoff:**
Notice the `executionTimeout` is set to 300 seconds (5 minutes). If your cluster has network latency issues during the k6 load test, the playbook might time out. We tuned this based on our P99 response times during load testing. Setting it too low causes false negatives; setting it too high leaves the incident unresolved in the audit log for too long.

---

### Failure Modes and Real-World Lessons Learned

During the validation phase, we hit three specific failure modes that are not documented in the Grafana docs. Here is how we fixed them:

#### 1. The Token Refresh Race Condition
**Symptom:** The `soar-adapter` binary crashes immediately after reporting "Playbook Success," only for the next run to fail with a `401 Unauthorized`.
**Cause:** Grafana Enterprise refreshes long-lived admin tokens periodically or upon specific events (like rolling deployments). Our Go adapter cached the token at startup.
**Fix:** We implemented a periodic heartbeat (`ping` every 5 minutes) using `curl -X GET /api/authn/login` to fetch a fresh session cookie or token before every playbook execution call. This adds ~20ms latency but ensures reliability.

#### 2. k6 Connection Pool Exhaustion
**Symptom:** When the k6 load test ramped up to 25 virtual users, the Grafana API calls started failing with connection refused, not due to logic errors, but because the internal kube-proxy was overwhelmed by the sheer number of concurrent HTTP requests from the Go adapter.
**Fix:** We increased the `MaxIdleConns` in our Kubernetes Service definition for the Grafana cluster and limited the `k6` executor ramp-up speed. Specifically, we reduced the VUS target from 25 to 15 for the initial validation phase until we confirmed connection pool stability.

#### 3. False Positives from Metric Latency
**Symptom:** The alert fired, triggering the playbook. However, the `kubectl scale` command timed out because the node reporting high CPU was actually a k6 pod that had just evicted itself or crashed mid-test, leading to invalid metrics.
**Fix:** We added a pre-condition check in the Grafana Alert rule using a second query: "Is this metric from a stable node?" The SOAR playbook now skips execution if the target resource reports `NotReady` status in the kubelet API before running any actions.

---

### Final Thoughts on Implementation Strategy

Automating incident response with load testing validates two distinct things: the *correctness* of the logic (does it scale down the pod?) and the *resilience* of the pipeline (can Grafana handle the API calls without dropping connections?).

The biggest takeaway is that "set and forget" playbooks rarely survive production load. You must instrument your automation layer itself. The Go adapter pattern allows you to add custom logic (token refreshing, circuit breakers for API rate limits) that standard alerting rules lack.

If you are building this stack, prioritize the bridge code (the Go adapter) over the playbook logic. That is where the single points of failure lie. Document your token rotation strategies and retry loops explicitly in your runbooks; that's the only thing separating a demo environment from a production-grade response system.
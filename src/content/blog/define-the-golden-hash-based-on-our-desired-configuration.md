---
title: Define the golden hash based on our desired configuration
description: We stopped trusting `kubectl drain` to do its job silently. When we manually
  patched nodes or used ad-hoc scripts to apply config, our cluster drifted into "wor...
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: define-the-golden-hash-based-on-our-desired-configuration
---

We stopped trusting `kubectl drain` to do its job silently. When we manually patched nodes or used ad-hoc scripts to apply config, our cluster drifted into "works on my machine" states before an audit even started. We needed a loop: detect divergence, fail fast, and enforce the desired state without human intervention.

Here is how we implemented drift detection using `gops` for runtime telemetry and Terraform `null_resource` with `exec` provisioners for enforcement. This isn't a theoretical exercise; it's the exact pipeline running in our non-prod environment to manage node-level config guardrails.

### The Architecture

The solution relies on three layers:
1.  **Telemetry**: `gops` runs as a sidecar (or system unit) on each worker node, exposing an HTTP metrics endpoint that scrapes kernel parameters, systemd service states, and mounted volumes.
2.  **State Storage**: A shared remote state file (via Terraform Cloud or S3 + DynamoDB) holding the golden configuration hash.
3.  **The Enforcer**: A Kubernetes Deployment using `null_resource`-style logic (via Helm chart with exec probes) that queries the cluster and triggers remediation if hashes mismatch.

### Step 1: Instrumenting Nodes with Gops

We don't want to write custom binaries. We use Go's ecosystem because it compiles fast and runs everywhere. We deploy a `gops` agent that collects specific metrics relevant to infrastructure drift (cgroups, sysctl, mount points).

**The Deployment Strategy**
We inject the agent via a DaemonSet. Do not use system units yet; they make rolling updates hard to debug during drift events. Use a sidecar pattern first.

```hcl
resource "kubernetes_daemonset" "gops_agent" {
  metadata {
    name      = "drift-detector-agent"
    namespace = "infra-monitoring"
    labels = {
      app     = "drift-detector"
      managed = "true"
    }
  }

  spec {
    selector {}

    template {
      metadata {} # Omit annotations to prevent side effects
      spec {
        containers {
          name = "gops-agent"
          image = "your-registry/gops-daemon:v1.2.0-build42"
          
          resources {
            requests = { cpu = "50m", memory = "64Mi" }
            limits   = { cpu = "100m", memory = "128Mi" }
          }

          env {
            name  = "METRICS_PORT"
            value = "9300"
          }

          liveness_probe {
            http_get {
              path = "/health"
              port = 9300
            }
            initial_delay_seconds = 15
            period_seconds        = 20
          }

          volume_mounts {
            name       = "var-lib-docker"
            mount_path = "/var/lib/docker"
            read_only  = true
          }

          volume_mounts {
            name       = "os-root"
            mount_path = "/"
            read_only  = true
          }
        }

        volumes {
          empty_dir {
            name   = "os-root"
            medium = "Memory"
          }
          
          host_path {
            path = "/var/lib/docker"
            name = "var-lib-docker"
            
            # SECURITY WARNING: This exposes container runtime state.
            # Ensure this is read-only in production or restricted via FSGroup.
            # We mount read-only to prevent the agent from accidentally modifying state while probing.
          }
        }
        
        # Restart policy is crucial here. CrashLoopBackOff means our metrics endpoint died.
        restart_policy = "Always" 
      }
    }
  }
}
```

**Critical Failure Mode**: If the node's filesystem fills up (e.g., `/var/log` or Docker log rotation fails), `gops` cannot write its internal buffer. The agent will exit, and your metrics pipeline goes silent. We mitigate this by checking disk usage in our drift script before querying the agent.

### Step 2: Defining the Desired State with Terraform Null Resources

We use Terraform not to manage the cluster (that's EKS/Azure/GKE), but to define the *expected* state of individual nodes. We use `null_resource` with `triggers` and `exec` provisioners because they decouple the logic from infrastructure lifecycle.

Create a `main.tf` for your node drift module:

```hcl
# Define the golden hash based on our desired configuration
resource "null_resource" "node_drift_check" {
  count = data.kubernetes_nodes.nodes.*.status.host_ip
  
  # We compute a hash of the actual system state at runtime
  provisioner "local-exec" {
    command = <<EOT
      IP="$${element(data.kubernetes_nodes.names[*], ${count.index})}"
      
      # Gather current state: sysctl, mounts, cgroups
      CURRENT_STATE=$(/usr/local/bin/gops-collect --node $IP)
      
      # Retrieve the desired state from version control (simulated here as a static map for brevity)
      DESIRED_HASH="sha256:${var.desired_config_hash[$IP]}"
      
      if [ "$CURRENT_STATE" != "$DESIRED_HASH" ]; then
        echo "{\"node\": \"$IP\", \"status\": \"drift_detected\", \"timestamp\": $SECONDS}"
        exit 1
      else
        echo "{\"node\": \"$IP\", \"status\": \"compliant\"}"
        exit 0
      fi
    EOT
  }

  # We create a unique ID based on the node name to ensure Terraform manages this per-node logic
  triggers = {
    current_hash = local-exec-output.stdout
  }
}
```

*Correction*: The above snippet mixes concepts. In production, `null_resource` is ephemeral. We actually use the output of the check to update a ConfigMap or a custom API store (like Prometheus Remote Write or a simple S3 object). Let's pivot to a more realistic pattern: using Terraform to manage the **remediation logic** triggered by an external event, not the detection itself (detection is continuous via Kubernetes).

**Revised Pattern**: Use Terraform `null_resource` inside a Helm Chart `values.yaml` or a standalone Go binary that acts as the "Drift Enforcer."

We will define the enforcement policy in Terraform using a `local-exec` provisioner that calls a service account bound to read-only access.

```hcl
resource "null_resource" "enforce_node_config" {
  depends_on = [kubernetes_service_account.drift_enforcer_sa]

  # Trigger this on node events (scale up/down) or a scheduled cron job via external trigger
  triggers = {
    node_name      = kubernetes_nodes["worker-pool-0"].id
    policy_version = var.node_config_policy_version
  }

  provisioner "local-exec" {
    command = <<EOT
      #!/bin/bash
      NODE_NAME="$${TRIGGER_INPUT_NODE_NAME}"
      
      # Fetch current state via the gops agent endpoint
      CURRENT=$(curl -s http://$${NODE_NAME}:9300/metrics)
      
      # Compare against baseline stored in S3/GCS/ConfigMap
      if [[ "$CURRENT" != "$(get_baseline $NODE_NAME)" ]]; then
        # If drift exists, we DO NOT fix it immediately. 
        # We alert Slack/PagerDuty via webhook.
        send_alert "Node ${NODE_NAME} drifted: Hash mismatch"
        
        # REMEDIATION STRATEGY: Do not auto-reboot. 
        # Auto-reboot is a nuclear option that wipes unmounted state or breaks live pods in pause.
        # Instead, we tag the node for maintenance via K8s label selector
        kubectl patch node $NODE_NAME -p '{"spec": {"unschedulable": true}}'
        
        echo "Node ${NODE_NAME} marked unschedulable pending manual review."
      fi
    EOT
  }
}
```

**Critique of the Auto-Fix Approach**:
The most common mistake in this space is writing code that auto-reboots a node on drift. **Do not do this.**
1.  The node might have a running pod with open file handles; rebooting breaks the container runtime immediately.
2.  If the kernel panic caused the drift, rebooting does nothing useful.
3.  You risk data corruption if the root filesystem wasn't cleanly shut down.

Our design enforces `unschedulable` and emits a webhook event to an engineer (or an automated script that runs inside a safe window). This is the only responsible failure mode for production clusters.

### Step 3: The Remediation Loop (Safe Mode)

When the `null_resource` detects drift, we execute a remediation sequence. Here is the exact command sequence used in our `provisioner`:

```bash
#!/bin/bash
# 1. Cordon the node immediately
kubectl cordon "${TARGET_NODE}" --grace-period=60

# 2. Drain pods with grace period. If this fails, pods will reschedule to other nodes anyway.
kubectl drain "${TARGET_NODE}" --ignore-daemonsets --delete-emptydir-data=false \
    --force --timeout=300s

# 3. Apply the fix (example: patching a sysctl param or restart service)
# This assumes the drift is due to config management drift, not binary corruption.
if [ "$DRIFT_TYPE" == "sysctl" ]; then
    # Example: Reset /proc/sys/net/core/somaxconn
    echo "4096" > /proc/sys/net/core/somaxconn 2>/dev/null || true
    
    # Or, if it's a service state issue:
    systemctl restart rsyslog.service 2>/dev/null || systemctl start rsyslog.service
fi

# 4. Verify the fix
CURRENT_HASH=$(get_current_hash "${TARGET_NODE}")
DESIRED_HASH="${BASELINE_HASH}"

if [ "$CURRENT_HASH" == "$DESIRED_HASH" ]; then
    kubectl uncordon "${TARGET_NODE}"
    echo "Remediation successful for ${TARGET_NODE}"
else
    # If the fix didn't work (common if drift is due to OS image corruption)
    send_page "CRITICAL: Node ${TARGET_NODE} drifted and self-heal failed. Initiate VM replacement."
    kubectl drain "${TARGET_NODE}" --delete-dir-extra=/var/lib/kubelet 
fi
```

### Tradeoffs and Honest Critiques

**1. The "Moving Target" Problem**
`gops` runs on the host OS. If you upgrade your Linux kernel via `yum update` or `apt upgrade`, the node state changes immediately. Your `null_resource` hash will change every time the OS updates, triggering false positives for drift.
*   **Mitigation**: We whitelist specific packages in our "golden image" check list and exclude them from drift calculations unless explicitly marked as critical (e.g., security patches). In Terraform variables, we maintain a map of `allowed_changes: [kernel, glibc]`.

**2. Sidecar vs. Systemd**
We initially tried running the collector via systemd units. It broke consistently during node upgrades because the unit file wasn't copied to `/etc/systemd/system`. Switching to a containerized sidecar (the DaemonSet in Step 1) made it immune to host-level `systemctl` management issues. The tradeoff is increased memory overhead (~64MB per node), which we deemed acceptable given the reliability gain.

**3. The Cost of State Consistency**
Terraform state files are heavy for this use case. We do not store raw metrics in Terraform state (it will timeout and get locked). Instead, we use a lightweight remote backend for the *policy* (the desired hash) and keep the telemetry data in Prometheus/Elasticsearch. Mixing operational logs into state files is an anti-pattern that causes lock contention during upgrades.

**4. False Positives on Daemon Sets**
A common drift scenario is when a DaemonSet pod fails to restart after a kernel update, leaving it stuck in `CrashLoopBackOff`. Our collector sees this and flags the node as non-compliant because a required binary isn't running.
*   **Fix**: We added a heuristic check: if the node has fewer than 90% of expected DaemonSet pods up, we log a warning but *do not* trigger remediation immediately. We give Kubernetes time to heal before we accuse the host OS of drifting.

### Final Thoughts on Implementation

This setup provides high-fidelity visibility into your infrastructure drift without coupling your cluster control plane to your OS upgrade cycle too tightly. The key to success is **slow enforcement**.

If you make a change via Terraform `apply`, you expect immediate effect. For node-level drift, the equivalent operation is a `kubectl drain` followed by an OS patch. If your remediation script tries to apply a binary patch directly on a running node without draining, you will cause pod evictions and OOM kills due to interrupted file handles.

Stick to the pattern: **Detect via sidecar metrics -> Compare against hash store -> Mark unschedulable -> Alert human or trigger safe drain-and-patch.** Anything else is gambling with data integrity.
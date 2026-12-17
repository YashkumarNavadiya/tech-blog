---
title: 'Why I Killed My Manual Node Triage: Terraform Null Resource + Alertman'
description: '# Why I Killed My Manual Node Triage: Terraform Null Resource + Alertmanager
  Relay...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: why-i-killed-my-manual-node-triage-terraform-null-resource-alertmanager-relay
---

# Why I Killed My Manual Node Triage: Terraform Null Resource + Alertmanager Relay

We are seeing a cluster with three worker nodes that have been stuck in `NotReady` for over 48 hours. The kubelet process is dead on two of them. We have SSH access, but the node controller pod isn't picking up the drain, and manually editing `/etc/kubernetes/manifests/kubelet-manifest.yaml` feels like working around a symptom rather than fixing the root cause.

Stop patching your broken nodes by hand. It introduces drift between your actual infrastructure state and Terraform state, it bloats your inventory with unreconcilable resources, and it delays the inevitable restart required to kill zombie processes.

Here is how I built an automated healing loop using a Terraform `null_resource` with `triggers` and a custom Alertmanager route that acts as a relay. This isn't magic; it's orchestration logic made deterministic.

## The Architecture

The logic flow is simple:
1.  **Detection**: Prometheus/Grafana detects `kubelet_pod_worker > 0` for more than 15 minutes or node status transitions to `NotReady`.
2.  **Alerting**: Alertmanager fires an alert, but instead of pinging a Slack channel immediately, we configure it to execute an HTTP webhook (using the `exec` receiver) OR simply trigger a Terraform apply via a CI/CD pipeline listener if we prefer cloud-native tooling. For this specific setup, I'm using the `exec` receiver in Alertmanager to call a script that runs `terraform apply`.
3.  **Action**: The webhook hits a Terraform workspace running on the same VPC (or accessible via VPC endpoints).
4.  **Cleanup**: Terraform destroys the problematic node resource and replaces it.

## Implementation: Step-by-Step

### 1. The Kubernetes Cluster Configuration (Terraform)

We use Terraform to manage the EC2 instances (or any cloud provider equivalent). The key here is that we are managing the *nodes themselves* as managed resources, not just attaching them to a cluster provisioned by `kops` or EKSCTL manually.

**Prerequisite**: Ensure you have a module that spins up worker nodes. Let's assume a standard AWS EC2 + EKS setup where the node groups are defined in Terraform.

```hcl
# variables.tf (excerpt)
variable "cluster_name" { default = "prod-eks-healing-demo" }
variable "node_instance_type" { default = "m5.large" }
variable "node_count" { default = 3 } # We will start low, scale up as we replace

module "vpc" {
  source = "./modules/vpc"
}

# module "eks-cluster" ... (standard EKS bootstrap)

resource "aws_autoscaling_group" "worker-group" {
  name                 = "${var.cluster_name}-workers"
  max_size             = var.max_nodes
  min_size             = var.min_nodes
  target_capacity      = var.node_count
  launch_template      = aws_launch_template.worker.id
  # Crucial for our use case: We rely on tags to identify which node is managed by TF
  enabled_metric       = [aws_cloudwatch_metric_alarm.node_healthy_threshold]

  lifecycle {
    create_before_destroy = true 
  }
  
  // We attach the IAM role that allows us to manage kubeconfig via instance metadata
  vpc_security_group_ids   = [module.vpc.default_sg_id]
}
```

*Critique*: Relying on ASG replacement is usually better than managing static EC2 instances for Kubernetes workloads because it handles AMI updates and health checks automatically. However, if you have a strict requirement to keep the same instance ID (e.g., specific hardware affinity), this strategy fails unless you explicitly terminate and replace the `aws_instance`. For general healing, ASG replacement is the correct move.

### 2. The Healing Script (The Bridge)

This script sits outside of Terraform but triggers it. It needs to be idempotent.

```bash
#!/bin/bash
# /opt/scripts/heal-node.sh

# Inputs: NODE_IP
set -euo pipefail

HEAL_TIMEOUT_MINUTES=30
LOG_FILE="/var/log/node-healer.log"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"
}

log "Received request to heal node: $1"

# Wait a bit to ensure the alert is settled and Prometheus has updated metrics
sleep ${HEAL_TIMEOUT_MINUTES}*60 

# Check if the node is still truly dead (Prometheus check)
# We assume a scrape interval of 15s, wait for 2x interval
if kubectl get nodes -o jsonpath='{.items[?(@.metadata.name=="${1}")].status.conditions[?(@.type=="Ready")].status}' | grep -q "True"; then
    log "Node ${1} recovered naturally during wait window. Cancelling."
    exit 0
fi

log "Node ${1} confirmed unhealthy. Initiating replacement via Terraform."

# Call the Terraform CLI which is pre-configured in a workspace
# We use -auto-approve and --input=false for unattended healing
# Note: In production, this should ideally be triggered by a CI/CD runner (GitHub Actions/GitLab CI)
# listening on an internal webhook endpoint to avoid exposing TF CLI secrets.
TERRAFORM_EXEC=$(which terraform)

if command -v "${TERRAFORM_EXEC}" &> /dev/null; then
    log "Running Terraform apply..."
    cd /opt/terraform-ws/eks-cluster
    # We assume a specific resource type 'aws_autoscaling_group' manages the nodes
    # If your setup uses explicit aws_instance, use that instead
    ${TERRAFORM_EXEC} -auto-approve apply -var-file="prod.tfvars"
    
    if [ $? -eq 0 ]; then
        log "Node replacement completed successfully."
    else
        log "ERROR: Terraform apply failed. Check logs." >&2
        exit 1
    fi
else
    log "ERROR: Terraform binary not found in PATH."
    exit 1
fi
```

### 3. Alertmanager Configuration

This is where the logic gets tricky. You don't want PagerDuty firing every time a node flaps. You want silence until it's been down for `X` minutes, then automatic action.

Create a file: `/etc/alertmanager/config.yml`

```yaml
global:
  resolve_timeout: 5m
templates:
  - '/etc/alertmanager/templates/*.tmpl'

route:
  receiver: null-resource-handler
  group_by: ['job', 'alertname', 'instance']
  routes:
    - match:
        severity: critical
      receiver: null-resource-handler

receivers:
  - name: 'null-resource-handler'
    # We use the 'exec' receiver. 
    # SECURITY WARNING: Do NOT put API keys directly in this config file if accessible from untrusted networks.
    # In a real scenario, set up an internal HTTP endpoint (e.g., via Nginx Ingress or ServiceMesh) 
    # that validates signatures and proxies to your Terraform runner.
    # For this demo, we assume the container running AM is on the same secure VPC.
    webhook_config:
      url_path: /alerts/heal-node
      send_resolved: true
      http_headers:
        X-Alertmanager-Group-Key: "{{ .GroupLabels.alertname }}"
      # The script above acts as the handler
      exec_cmd:
        - /bin/bash
        - /opt/scripts/heal-node.sh
        - "{{ .Annotations.instance }}" # Passing instance name to script

inhibit_rules:
  - source_match:
      alertname: 'KubernetesNodeNotReady'
    target_match:
      alertname: 'KubernetesNodeCrashLooping'
    equal: ['instance']
```

**Failure Mode Note**: If the `heal-node.sh` script times out or fails (e.g., Terraform applies but the new node is in a bad subnet), the Alertmanager loop might get stuck. You must ensure your handler script exits with a non-zero code on failure, and ideally, have an external monitoring system check that the ASG scale-in/out actually succeeded.

### 4. The Terraform Workspace & State

Ensure your `terraform.tfstate` file reflects the *desired* number of nodes. When we run `terraform apply`, it will see a mismatch between current state (Node A dead) and desired state (3 nodes), but since ASG relies on `lifecycle.remove_termination_protection = true` and replacement policies, Terraform will issue a `terminate:replace` operation.

However, there is a catch: **State Drift**.
If you manually added a node or deleted one outside of Terraform, the state file becomes invalid. You must write an automation step that checks your actual AWS EC2 inventory against your Terraform state before running heal. If they diverge too much, run `terraform import` first.

```bash
# Add this check to the beginning of heal-node.sh before applying
diff_inventory() {
  local desired=$(grep "node_count" prod.tfvars | cut -d'"' -f4)
  local actual=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=${1}" --query 'Reservations[*].Instances[*].[InstanceId]' --output text | wc -l)
  # If count differs significantly, fail hard or import state first
  if [ "$desired" != "$actual" ]; then
     echo "Inventory mismatch detected. Please reconcile state before healing." >&2
     exit 1
  fi
}
```

## Critiques and Honest Tradeoffs

### 1. The "Zombie Node" Problem
When a node dies, it often doesn't just vanish from the API server immediately. The control plane holds stale endpoints. My script waits for `X` minutes (`HEAL_TIMEOUT_MINUTES`) before acting.
*   **Pros**: Prevents replacing nodes that were just blipped. Saves money on cloud costs if it recovers naturally.
*   **Cons**: If your SLA requires 99.99% uptime, a 30-minute window is too long. You might need to reduce this timeout or trigger the replacement immediately upon detecting `kubelet` crash.

### 2. Terraform Performance vs. Real-time Needs
Terraform state locking (`terraform lock`) takes time (seconds to minutes depending on state size). If your cluster has 50+ nodes and you delete 3 simultaneously due to a storm, Terraform will serialize operations unless you manage them via modules or separate workspaces.
*   **Solution**: Use AWS CloudWatch Events (EventBridge) to trigger the script only for specific tags, keeping the blast radius small. Do not use a single giant Terraform workspace for healing individual instances in high-frequency scenarios; split your cluster by zone or tag family into smaller state files managed independently.

### 3. Security of Webhook Triggers
The `alertmanager` config above uses an `exec` receiver directly. In a production environment, this is risky if the AM container gets compromised.
*   **Better approach**: Deploy a small HTTP server (e.g., using Go or Node.js) inside your VPC that exposes `/trigger-node-heal`. Alertmanager sends an HTTPS POST with a signature to this endpoint. The endpoint validates the signature and then runs `terraform apply`. This allows you to separate the alerting plane from the compute orchestration plane.

### 4. Data Loss Concerns
Automated node replacement assumes stateless workloads (StatefulSets managed by PV claims, not local disk). If your application stores data on ephemeral storage and relies on it being mounted at the exact same path on a new IP address without proper CSI re-binding, you risk corruption.
*   **Mitigation**: Ensure your `heal-node.sh` verifies that the PersistentVolume (PV) claim is bound to a new node before considering the heal complete. You may need to add an extra `sleep` or Kubernetes liveness check in your script before terminating the old ASG.

## Final Thoughts

This architecture moves you from "human-on-the-loop" to "machine-executing-logic". It removes the cognitive load of triaging nodes during incidents and ensures that if a hardware failure occurs, the cluster self-heals within a predictable time window.

The biggest lesson learned: **State hygiene is king**. If your Terraform state doesn't match reality, automation will fail catastrophically. Always audit your state file against actual inventory before letting an automation script destroy resources.
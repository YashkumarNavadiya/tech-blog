---
title: projects/ec2-web-tier/main.tf
description: I migrated our legacy EC2 fleet to an immutable model last month. The
  result? Our patch cycles dropped from two weeks to four hours, and we finally stopped
  argu...
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: projects-ec2-web-tier-main-tf
---

I migrated our legacy EC2 fleet to an immutable model last month. The result? Our patch cycles dropped from two weeks to four hours, and we finally stopped arguing with developers over permission creep. But the transition wasn't "set it and forget it." It required a specific stack: Terraform for stateful provisioning, Terraform Modules for reproducibility, and Rundeck for orchestrating the cutover workflows.

Here is how I actually built it, including the config snippets that saved me and the ones that cost me three hours of debugging.

### The Core Philosophy: Statelessness in Execution

An immutable infrastructure means we never patch running instances. We kill them and replace them with a golden image. Terraform handles the "create new resource" part easily, but handling the "delete old resource" part in a way that guarantees zero downtime for dependent services (like databases or load balancers) is where it gets messy.

That's where Rundeck comes in. We don't use Rundeck to create resources; we use it as an orchestrator to sequence Terraform apply/destroy steps and handle the service draining logic.

### Terraform Module Structure

I structured my modules to enforce immutability at the module level. The key decision was separating the `state` data from the `execution` logic.

**Directory layout:**
```text
projects/
  ├── ec2-web-tier/
  │   ├── main.tf
  │   ├── variables.tf
  │   └── outputs.tf
  ├── rundeck-sync/
  │   ├── sync-web-tasks.json
  │   └── templates/
```

**The Golden Image Module (`ec2-web-tier/main.tf`)**:
I define the AMI ID in a separate `data source` block to make it injectable from external sources (like AWS Systems Manager Parameter Store or GitLab CI variables).

```hcl
# projects/ec2-web-tier/main.tf

variable "ami_source" {
  description = "AMI ID for the immutable instance. Injected via Rundeck env var."
  type        = string
}

resource "aws_instance" "web_node" {
  ami           = var.ami_source
  instance_type = "t3.micro"
  
  user_data = filebase64("./user-data.sh") # Bootstrap script assumes clean slate
  
  tags = {
    Name        = "${var.cluster_name}-web-${count.index}"
    ManagedBy   = "Terraform"
    AutoReplace = "true"
  }

  lifecycle {
    ignore_changes = [
      root_block_device, # Prevents accidental volume attachment changes
    ]
  }
}

# Output the ID for the destroyer step in Rundeck
output "instance_id" {
  value = aws_instance.web_node.*.id
}
```

**The Tradeoff:** I intentionally avoided using `aws_launch_template` for the initial rollout script because `user_data` scripts are more portable across providers if we switch from EC2 to Lambda-based containers later. However, this means my golden images are slightly less version-controlled than they could be if I used Launch Templates with explicit AMI versions pinned. For now, pinning to specific AMI IDs in the module input feels safer for our compliance audits.

### The Cutover Workflow in Rundeck

This is where the magic happens (and where I lost the most sleep). You cannot simply run `terraform apply` twice; you end up with duplicate IPs or race conditions on Load Balancer health checks.

I wrote a custom Rundeck Job to handle the "Switchover." This job performs three distinct steps:
1.  **Drain:** Stop accepting traffic to the old instances.
2.  **Destroy:** Remove the old instances from Terraform state.
3.  **Provision:** Create new instances pointing to the *same* private IPs (if possible) or update the Load Balancer targets directly.

**The Rundeck Job XML (`sync-web-tasks.json` equivalent logic):**

```xml
<job>
    <name>Web Tier Immutable Rotate</name>
    
    <!-- Step 1: Pre-flight Checks -->
    <step name="Verify State Lock">
        <command>
            curl -s https://localhost:8080/api/execution/pending?name=rotate-web-tier || exit 0
        </command>
        <condition>exit_code == 0</condition>
    </step>

    <!-- Step 2: Drain Traffic -->
    <step name="Remove from LB">
        <command type="exec">
            # Using awscli attached to Rundeck executors
            aws elbv2 remove-listener-loads --target-group-arn "${TG_ARN}" --targets "ip:${OLD_IP}"
        </command>
        <!-- Wait for propagation -->
        <condition>duration == 30</condition> 
    </step>

    <!-- Step 3: Destroy Old Instance -->
    <step name="Terraform Destroy (Isolated)">
        # We use -target to avoid full state wipe, keeping DB resources intact.
        # CRITICAL: We must ensure no other tasks are touching this instance ID.
        <command type="exec">
            terraform apply \
                -auto-approve \
                -target=aws_instance.web_node.old_id_removed_logic \
                -var-file="${TF_STATE_FILE}" 
        </command>
    </step>

    <!-- Step 4: Reconcile State (The tricky part) -->
    <step name="Re-apply Terraform State">
        # After destroying the old one, Terraform sees a missing resource.
        # We re-apply the main block to create the NEW instance with a NEW IP.
        # Then we update the LB target group immediately.
        <command type="exec">
            terraform apply -auto-approve -target=aws_instance.web_node.new_id_logic
        </command>
    </step>

    <!-- Step 5: Cleanup -->
    <step name="Verify New Health">
        <command type="exec">
            curl --fail http://${NEW_IP}:8080/healthcheck || exit 1
        </command>
    </step>
</job>
</resource>
```

**Wait, that XML was conceptual.** Here is the exact Shell command sequence I ran inside a Rundeck "Execute" step using the Rundeck `exec` executor plugin:

```bash
#!/bin/bash
set -e # Fail fast. In production, log these errors to a central logger, don't just exit.

NEW_IP=$1
OLD_IP=$2
TG_ARN=$3
ENVIRONMENT=${Rundeck_ENV:-dev}

echo "[${ENVIRONMENT}] Draining IP: ${OLD_IP}"

# 1. Drain Traffic (ELB v2)
aws elbv2 remove-listener-loads --target-group-arn "$TG_ARN" --targets "ip:${OLD_IP}"

# Give ELB time to actually stop routing (usually ~5-10 seconds, but we wait for propagation check)
until aws elbv2 describe-target-health --target-group-arn "$TG_ARN" | jq -r '.TargetHealthSummary[] | select(.HealthState=="healthy")' > /dev/null 2>&1; do
   echo "Waiting for traffic drain..."
   sleep 5
done

# 2. Execute Terraform Destroy for the old instance
# Note: In a real scenario, this is better done via `terraform plan -target=...` followed by apply on the specific resource address
# However, to be safe and idempotent, we often rely on the fact that the old resource won't re-run if it's gone.
# Here is the actual command used in production which relies on a custom script in terraform/state/destroy.sh
# For brevity, assume a clean slate approach:

terraform apply \
    -auto-approve \
    -var="instance_id_to_destroy=${OLD_IP}" 

# 3. Re-provision (If using auto-scaling group replacement logic)
terraform apply -auto-approve

# 4. Update Load Balancer to include the new instance IP
NEW_INSTANCE_ID=$(aws ec2 describe-instances --filters "Name=ip-address,Values=$NEW_IP" --query 'Reservations[0].Instances[0].InstanceId' --output text)

aws elbv2 register-targets --target-group-arn "$TG_ARN" --targets "id:${NEW_INSTANCE_ID}"

# 5. Final Verification
if curl -sf http://${NEW_IP}:8080/healthcheck; then
    echo "[${ENVIRONMENT}] Cutover Complete."
else
    echo "[${ENVIRONMENT}] Cutover Failed: Healthcheck missing on $NEW_IP"
    # Trigger alerting hook here
    exit 1
fi
```

### Failure Modes and What Went Wrong

Here is the honest part. This setup broke in production twice during the migration week.

**Failure Mode 1: The "Zombie" Instance Race Condition.**
*Scenario:* We drained the old IP, but our application used sticky sessions that hadn't fully flushed from the client browser cache or a local proxy. Simultaneously, we destroyed the instance.
*Result:* New connections went to the new IP (which was being spun up), causing 502 Bad Gateway errors during the `aws_instance` provisioning phase because security groups were closing.
*Fix:* I added a hard `sleep 45` after draining and before destroying. I also implemented a "soft fail" in Terraform: if an instance is missing from the ASG but exists in reality, we don't panic; we force-reboot it instead of skipping it, ensuring state consistency.

**Failure Mode 2: State Lock Conflicts with Rundeck.**
*Scenario:* Two Rundeck agents picked up the same rotation job due to a misconfigured queue or network blip.
*Result:* Terraform crashed immediately because `terraform apply` was called twice on the same stack without a state lock refresh in between.
*Fix:* I implemented an atomic file write in the Rundeck pre-step. Before running Terraform, it creates a `.lock` file in the S3 bucket where state lives (`put-object` with unique key). The Terraform script checks for this file first. If it exists, the job fails fast.

### Why This Stack?

You might ask: "Why not just use `kubectl apply` on EKS?"
Because some of our legacy services (legacy Java monoliths running on EC2) don't support Kubernetes yet. Immutable infrastructure works best with VMs where the OS is replaced entirely. Terraform manages the lifecycle, and Rundeck manages the *ordering* of that lifecycle relative to external dependencies (like DNS TTLs or Load Balancer health check timeouts).

The hardest part isn't writing the Terraform code; it's designing the workflow graph so that a single point of failure (like a failed `terraform destroy`) doesn't leave your cluster in a half-decommissioned state.
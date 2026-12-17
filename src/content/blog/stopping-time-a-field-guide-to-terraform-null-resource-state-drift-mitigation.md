---
title: 'Stopping Time: A Field Guide to Terraform `null_resource` State Drift '
description: '# Stopping Time: A Field Guide to Terraform `null_resource` State Drift
  Mitigation...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: stopping-time-a-field-guide-to-terraform-null-resource-state-drift-mitigation
---

# Stopping Time: A Field Guide to Terraform `null_resource` State Drift Mitigation

I've been fighting state drift for years. Not the kind where you lose data, but the "he said, she said" drift where AWS thinks an instance exists at 10.0.0.5, my database logs show it crashed yesterday, and Terraform's state file is confidently listing it as `instance.status = "running"`.

When infrastructure code diverges from reality, you usually have three choices: manually delete the resource (risky), force-replace it in Terraform (causes downtime/reprovisioning costs), or live with the drift until the next major refactor.

My go-to pattern for handling edge cases, cleanup tasks, and specifically detecting/sanitizing state drift without touching the actual cloud API is the `null_resource` combined with `local-exec` providers and careful timeout management.

Here is how I implement this in production, the exact tradeoffs involved, and why I sometimes hate doing it.

## The Core Pattern: Sentinel Drift Detection

The architecture relies on a resource that does nothing useful other than execute a script against your environment to verify truth. If the script fails because a resource is missing when Terraform thinks it's there (or vice versa), we catch it immediately before `terraform apply` commits to a bad plan.

### The Implementation

We define a state file lock strategy or simply use an external validation step within the same module. Here is the standard implementation for detecting unmanaged drift on ECS services or EC2 instances that are spun up outside of Terraform (e.g., via CloudWatch Events triggered scripts).

```hcl
resource "null_resource" "drift_detector" {
  count = var.detect_drift ? 1 : 0

  # We use a timeout here. This is critical. 
  # If the external resource isn't responsive, we don't want to hang this forever.
  timeouts {
    read            = "30s"
    create          = "30s"
    update          = "30s"
    delete          = "5m" # Longer timeout for cleanup if drift is confirmed
  }

  triggers = {
    # Force re-evaluation whenever the target resource changes.
    # In a real scenario, you'd pass an ARN or specific ID here via data lookups.
    state_version = md5(jsonencode(var.environment)) 
  }

  provisioner "local-exec" {
    when      = "post_create"
    command   = <<-EOT
      #!/bin/bash
      set -euo pipefail
  
      REGION="${var.aws_region}"
      RESOURCE_TYPE="ecs"
      TARGET_ID="${var.target_service_arn}"

      echo "[$(date '+%Y-%m-%d %H:%M:%S')] Checking for drift on $TARGET_ID..."

      # Example: Check if ECS service is actually running via CLI
      # If this command returns non-zero, it means the resource is gone (drift)
      if [ -z "$(aws ecs describe-services --cluster ${var.ecs_cluster} \
          --services $(echo $TARGET_ID | cut -d'/' -f2) \
          --region $REGION --query 'Services[0].status' -o text 2>/dev/null)" ]; then
      
        echo "DRIFT DETECTED: Service $TARGET_ID is missing or stopped." 
        # Log to CloudWatch for audit trail
        aws logs put-log-group-entry-parameters \
          --log-group-name "/aws/terraform/state-drift-${var.environment}" \
          --log-stream-name "$(date +%s)" \
          --entries "File: /dev/stdin, [\"$(curl -fsSL https://raw.githubusercontent.com/norwoodj/hdrf/main/scripts/drift-repair.sh)\"]" || true

        # Optional: Auto-remediate? Be careful here. 
        # For state cleanup, we might need to 'force replace' this null_resource
        # which will remove it from the plan.
        
      else
        echo "Resource status matches expected state."
      fi
      
    EOT
  }
}
```

### Why `null_resource` and not `data "external"`?

In older versions of Terraform, we used `data "external"`. The problem is that `external` providers were experimental for a long time. `null_resource` is the stable, first-class citizen for execution logic in the plan/apply lifecycle.

The tradeoff here is that `null_resource` runs inside the Terraform apply process. If your script hangs or crashes, the entire apply fails. You cannot isolate this failure to a single resource without affecting the rest of the plan unless you use parallelism limits and retry logic outside the provisioner block (which we don't do here).

## Handling State Cleanup: The `null_resource` as a "Forget" Button

Sometimes, the biggest source of state bloat isn't orphaned cloud resources; it's Terraform thinking a resource exists when it doesn't. This happens after manual AWS console deletions or CI/CD pipeline explosions.

The pattern here is to make your own state entry optional. If the resource physically exists in AWS but not in code, your CI pipeline might try to recreate it. If you want to stop Terraform from managing a drifted resource *and* remove it from the state, you use a specific null_resource that forces replacement on every run until it finds the file missing.

However, there is a subtle failure mode here: **State Consistency**.

If I have a resource in my state (`aws_instance.old_node`), and I delete the VM manually via the console, Terraform still thinks `old_node` exists.
1.  Next apply runs.
2.  Plan shows "Instance to destroy".
3.  If we don't handle this, we get into a loop where Terraform tries to delete something it can't find (which it actually handles gracefully by skipping), OR we get "No changes. Your infrastructure matches your configuration."

Wait, that's the happy path. The unhappy path is when you want to *remove* the resource from state without deleting it immediately.

### The `count = 0` and `null_resource` Hybrid

A common pattern I use for "zombied" resources in state is to create a null resource that validates existence. If the check fails (resource missing), we trigger an action to remove the resource entry from the state file itself? **No, you cannot directly delete entries from the state file via `local-exec` without breaking the contract.**

This is where most tutorials lie. You *cannot* simply run a script that says "delete this from the state JSON" and have it work safely. The state file must be updated atomically by Terraform's own state backend (S3 + DynamoDB usually).

**The Honest Correction:**
You cannot fix state drift regarding missing resources solely by running `local-exec`. You must use `lifecycle { ignore_changes = ["tags", ...] }` or simply accept that the resource is gone and let Terraform skip it.

But what if you want to "adopt" a resource?
If a resource exists in AWS but not in state, you must manually run `terraform import`. The `null_resource` pattern helps you *detect* when you need to run `import`, but it cannot perform the `import` action automatically because Terraform needs a schema match.

## Real-world Failure Modes and Mitigation

### 1. The "Stuck Apply" Loop
If your `local-exec` script makes an API call (like checking RDS status) and that service is down, the check hangs.
*   **Failure:** Terraform apply hangs at the null_resource step indefinitely.
*   **Mitigation:** Always use `timeout {}`. If it times out, treat it as a failure. In the event of a timeout during drift detection, assume worst-case: the API is unreachable. You usually need to abort and check your credentials/network, not keep retrying infinitely in an automated pipeline.

### 2. Race Conditions on State Updates
Imagine you have a `null_resource` that checks if a tag exists.
*   Thread A reads state: Resource has Tag X.
*   User manually deletes Tag X in AWS Console.
*   Thread B runs apply: Plan shows "Tag X removed".
*   Apply executes, but the check inside `local-exec` sees no tag.
*   Script logs an error to stdout/stderr.

This isn't a functional failure usually, but it pollutes CI logs. In production, I route all `local-exec` output through a specific logger or AWS CloudWatch Logs to keep Terraform's default output clean for operators.

### 3. The "False Positive" Drift
Sometimes the resource is actually there, but the state file has stale data from a failed previous apply (e.g., resource created, then crashed mid-apply before state was updated).
*   **Scenario:** You have an `aws_instance`. It exists. State says it doesn't exist (because previous apply failed).
*   **Result:** Terraform tries to create it. The creation fails because the ID is taken (which shouldn't happen) or it's a different resource.
*   **Reality:** This is rare with AWS but common with Kubernetes providers.

### 4. Security Risks in `local-exec`
Never put secrets directly into the script string.
```hcl
# BAD: Putting key in HCL
command = "aws ec2 describe-instances --key-file $AWS_KEY"

# GOOD: Pass via environment variable injected by CI runner (GitHub Actions/GitLab CI)
command = <<-EOT
  # Script reads from env var set in the CI workflow, not hardcoded here
EOT
```
Even better, mount a secret manager or use a dedicated vault provider if you need to inject keys dynamically within the provisioner.

## Final Thoughts on the Pattern

The `null_resource` with `local-exec` is a Swiss Army knife, not a scalpel. It's great for "does this thing exist?" checks, but terrible for atomic state changes.

If you find yourself using `local-exec` to clean up state drift repeatedly, it's a symptom of a larger process issue:
1.  Is your CI pipeline failing silently?
2.  Are your `ignore_changes` blocks too permissive?
3.  Do you have proper monitoring (CloudTrail/Logs) to catch the deletion events before Terraform applies run?

The most robust solution isn't more `null_resources`. It's ensuring that every manual change is tagged, and every automated pipeline has a "cleanup" job that runs nightly to compare CloudTrail logs against the state file. If they don't match, alert on-call.

Don't rely on Terraform to clean up your messes indefinitely. Use the patterns here to *detect* the mess, then build an external loop (e.g., a GitHub Action cron job) that runs `terraform import` or fixes the state if needed.
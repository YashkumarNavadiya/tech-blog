---
title: modules/vpc/main.tf
description: '**Project:** `corp-policy-enforcement-via-tl;1`

  **Author:** SRE Tier 2 (Infrastructure)

  **Status:** Deployed to Staging, Observing Errors...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: modules-vpc-main-tf
---

**Project:** `corp-policy-enforcement-via-tl;1`
**Author:** SRE Tier 2 (Infrastructure)
**Status:** Deployed to Staging, Observing Errors

We stopped relying on the `# comment = "business-critical"` pattern three months ago. It was convenient, but it meant my brain and every other engineer's brain had a different view of what was critical until we broke production over a simple typo in a comment block. The new standard is explicit, machine-readable metadata using Terraform null-labels.

Below are the implementation notes, configuration examples, and the specific failure modes we encountered when rolling this out across our EKS cluster and VPC infrastructure.

### Why `null-label`?
Standard tags (e.g., AWS Resource Tags) are often polluted with billing info (`Environment=Prod`, `CostCenter=402`). We needed a separation of concerns:
1.  **Identity/Ownership:** Managed by IAM groups and Org Units.
2.  **State/Logic Flow:** Managed by `null-labels`.

The logic flow label tells Terraform *how* to handle the resource during apply, validate, or destroy. The identity tag tells us who owns the cost. Mixing these is where drift happens.

### Implementation Strategy: The Policy-as-Code Layer
We do not enforce this via AWS Tag policies (which are noisy and slow). We enforce it in the Terraform plan phase.

#### 1. The State File Schema
We updated our root `modules/` structure to accept a `policy` block instead of relying on comments. This ensures that if an engineer forgets a label, the `terraform plan` fails before it touches any state or cloud API.

```hcl
# modules/vpc/main.tf

variable "project_metadata" {
  type = object({
    name          = string # The resource logical name (e.g., "ingress")
    domain        = string # Business unit (e.g., "payments", "logging")
    state_role    = string # "critical", "staging", "disposable"
    lifecycle     = string # "ephemeral", "persistent"
    approval_code = string # Optional: "JIRA-123456"
  })
}

# We validate these immediately. No comments allowed in the variable block.
locals {
  is_critical_domain = var.project_metadata.domain == "payments" || var.project_metadata.domain == "core-finance"
  
  # If state_role is missing or invalid, plan fails here.
  validated_role = can(var.project_metadata.state_role) ? 
    validate_state_role(var.project_metadata.state_role) : 
    null
}

resource "null_resource" "policy_check" {
  count   = (local.is_critical_domain && var.project_metadata.state_role != "critical") ? 1 : 0
  
  triggers = {
    reject = "CRITICAL-RESOLVES-MISSING: Domain ${var.project_metadata.domain} requires state_role=critical"
  }

  provisioner "local-exec" {
    command = <<EOT
      echo "🚫 BLOCKED: Cannot deploy to domain '${var.project_metadata.domain}' without 'critical' label."
      exit 1
    EOT
  }
}
```

*Critique:* Using `null_resource` with `local-exec` for validation is heavy-handed but effective. It stops the plan immediately. An alternative is using `terraform validate` plugins or `pre-commit` hooks, but those require CI pipeline integration. Direct failure in `plan` gives instant feedback to the local engineer.

#### 2. Attaching Labels to Real Resources
Once validated, we attach these to the actual infrastructure resources. Note that not all cloud providers support Terraform null-labels directly on every resource type (e.g., some old GCP resource types only support tags).

**AWS Example:**
```hcl
resource "aws_s3_bucket" "logs_archive" {
  bucket = "${var.project_metadata.name}-logs"
  
  # We apply the logic flow label here.
  # This allows our destroy-lifecycle policies to recognize this as 'ephemeral' 
  # even if the tag name conflicts with a billing standard.
  tags_all = merge(
    var.project_metadata, 
    {
      "Terraform-Lifecycle-Role" : var.project_metadata.state_role
      "Terraform-Lifecycle-Type" : var.project_metadata.lifecycle
    }
  )
}
```

**GCP Example (Using GCE labels):**
```hcl
resource "google_compute_instance" "app_server" {
  name = "${var.project_metadata.name}-main"
  
  # Note: GCP uses standard metadata for this.
  metadata_startup_script = <<-EOT
    #!/bin/bash
    # We parse the Terraform-applied labels here to determine scaling behavior
    ROLE="${metadata["labels"]["Terraform-Lifecycle-Role"]}"
    if [ "$ROLE" == "ephemeral" ]; then
      # Run ephemeral cleanup tasks
      systemctl stop auto-updates
    fi
  EOT
  
  labels = {
    Terraform-Lifecycle-Role = var.project_metadata.state_role
    Terraform-Lifecycle-Type = var.project_metadata.lifecycle
  }
}
```

### Handling State Drift and Purging
The real value of null-labeling isn't just in `apply`; it's in `destroy` and state management. We use a "Garbage Collection" job that runs nightly against the Terraform state file, not the cloud provider APIs directly.

**The Failure Mode: Orphaned State Files**
We noticed engineers running `terraform init -overwrite` locally without committing to the remote state. If they created resources with incorrect labels (e.g., labeling a Prod DB as `disposable`), we wanted to ensure they couldn't accidentally run `terraform apply -target=...`.

We implemented a pre-commit hook that scans the `.tfstate` file for resources where:
1.  The `null-label` role is `critical`.
2.  The resource exists in AWS but the code path for deletion does not match the label (detecting logic drift).

**Command to audit state:**
```bash
# Pseudo-script logic for our CI/CD audit pipeline
TF_STATE_FILE="${TF_DIR}/terraform.tfstate"
LABEL_KEY="Terraform-Lifecycle-Role"

aws sts get-caller-identity | jq .Account > /tmp/account.txt
ACCOUNT_ID=$(cat /tmp/account.txt)

# Extract resources with critical labels from state
crITICAL_RESOURCES=$(jq -r '.resources[] | select(.attributes."${LABEL_KEY}" == "critical") | .resource_type' "$TF_STATE_FILE")

for resource_type in $CRITICAL_RESOURCES; do
    # Attempt to verify this exists in the remote account
    if aws ec2 describe-instances --filters "Name=tag-key,Values=$LABEL_KEY" "Name=tag-value,Values=critical" 2>/dev/null | grep -q "critical"; then
        echo "[PASS] Resource $resource_type is correctly labeled and present."
    else
        echo "[FAIL] Orphaned Critical Resource detected in State for $resource_type. Alerting SRE on-call."
        # Trigger PagerDuty webhook here
    fi
done
```

### Specific Failure Modes & Lessons Learned

1.  **The "Local Only" Trap:**
    The biggest issue was local development environments. When `terraform init` runs locally, it downloads the latest providers from the public registry. If we changed the state file to include a new label schema, but the remote backend hadn't synced the config yet, local plans would fail with "unknown variable."
    *   **Fix:** We pin provider versions in our private OCI/Harbor registry and use `terraform force_copy_backend` carefully during migrations.

2.  **Tag Name Collisions:**
    In AWS, you cannot have a tag key starting with `aws:` or certain reserved prefixes without hitting limits. While `null-labels` technically sit outside standard tags in our logic, we realized engineers kept trying to alias them to standard tags (e.g., `Environment`). We enforced strict naming: `Terraform-Lifecycle-Role`.
    *   **Consequence:** One engineer tried to map `state_role=prod` to an existing AWS tag key `Env`. Terraform allowed it, but our destroy hook failed because it expected the new key. We had to refactor the destroy logic to handle legacy mappings temporarily.

3.  **CI/CD Pipeline Latency:**
    Adding a null-label check increases plan time by roughly 0.5 seconds per resource (due to extra validation logic). In a large monorepo with 5,000 resources, this added ~15 minutes of planning time before we realized we needed to parallelize the validation step or move it to a pre-plan hook.
    *   **Adjustment:** We moved the heavy lifting to a `pre-commit` git hook that validates the JSON structure of the variable file against our schema before Terraform even runs.

### Conclusion (or lack thereof)
The shift from comment-based logic to explicit `null-labels` forced us to confront state drift head-on. It's noisy during migration, and we broke a few internal tools that relied on parsing comments from AWS console exports. But now, if an engineer types the wrong role in our S3 bucket policy, Terraform rejects it before the plan starts.

If you are considering this, start with one module (e.g., your networking layer). Do not enforce it globally across all legacy modules immediately, or your merge queue will break under the weight of 50+ rejected plans per hour while everyone rewrites their `main.tf`.
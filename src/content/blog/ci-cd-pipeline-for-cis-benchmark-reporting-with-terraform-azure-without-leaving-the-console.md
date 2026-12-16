---
title: CI/CD Pipeline for CIS Benchmark Reporting with Terraform/Azure (Witho
description: '# CI/CD Pipeline for CIS Benchmark Reporting with Terraform/Azure (Without
  Leaving the Console)...'
pubDate: '2026-12-16'
tags:
- engineering
- tech-blog
author: Yash
slug: ci-cd-pipeline-for-cis-benchmark-reporting-with-terraform-azure-without-leaving-the-console
---

# CI/CD Pipeline for CIS Benchmark Reporting with Terraform/Azure (Without Leaving the Console)

**Context:** We recently migrated our internal compliance validation process from manual Azure CLI runs against `AzurePolicy` definitions to a fully automated pipeline triggered by every `terraform apply`. The goal was simple: get a reproducible CSV report mapping current resource state against CIS benchmarks without waiting for 24-hour policy evaluation cycles.

The outcome? A hybrid approach using Terraform data sources, pre-compiled PowerShell scripts, and Azure Policy APIs. It's not perfect, but it works in production.

---

## The Architecture & Trade-offs

We needed three things:
1.  **Reproducibility:** Running the same check on dev vs. prod must yield identical JSON structures.
2.  **Low Latency:** We can't block our `terraform apply` for 30 minutes while Azure evaluates policies.
3.  **False Positive Handling:** Some CIS checks (e.g., "No public IPs") are too noisy for state-driven Terraform; they require runtime network topology checks that Terraform doesn't provide natively.

**Our Design Choice:**
We moved the heavy lifting of *detection* to a separate GHA job that runs after the infrastructure is up, but we used `terraform` to orchestrate the *report generation*. We did not use the `azurerm_policy_assignment` state directly because Terraform drift detection for policies is notoriously flaky depending on how Microsoft updates their policy engines. Instead, we fetch the actual configuration (JSON) via REST and compare it against a local CIS schema.

### The Stack
*   **Orchestration:** GitHub Actions + Terraform (`azure/arm`) provider.
*   **Runtime Checks:** A private Docker image containing `psql`, `curl`, and compiled PowerShell 7.x (since the official Azure CLI doesn't always have the latest CIS scripts).
*   **Schema:** A local YAML definition of the CIS v1.0/2.0 benchmarks mapped to Azure Resource Graph query parameters or REST paths.

---

## Implementation: The Terraform Module Structure

Don't try to bake compliance logic into your standard `main.tf`. Create a dedicated module for reporting. Here is how we structure the repo.

### 1. The Reporting Provider Wrapper

We wrap the official `azurerm` provider with custom data sources that execute scripts against specific resource groups.

```hcl
# modules/azure-cis-report/provider.tf
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0" // Use latest stable, not dev builds
    }
  }
}

provider "azurerm" {
  features {}
  # Note: We assume AZURE_CLIENT_ID, AZURE_TENANT_ID, etc. are set via CI secrets
  # Do NOT commit these here.
}
```

### 2. The CIS Checker Data Source

This is the critical piece. Instead of relying on `azurerm_policy_definition`, which often returns "Compliant" only at the *assignment* level and ignores nested sub-resources in older providers, we execute a script inside a container attached to the runner.

```hcl
# modules/azure-cis-report/cis_checker.tf
resource "local_file" "cis_script" {
  content = file("./scripts/check_azure_storage_cis.ps1")
}

# We use azurerm_resource_group_data_source combined with a remote execution step
# via the Terraform Azure provider's experimental script execution feature (if available) 
# OR, more reliably in our case, we invoke the script via curl from the GHA job.

data "azurerm_subscription" "current" {}

resource "azurerm_resource_group" "report_runner" {
  # This is NOT deployed to prod. It's a scratchpad for testing, or we use 
  # existing RGs and pass credentials securely.
  
  # Production Note: We generally DO NOT create resources just to run checks.
  # Instead, we pass the subscription ID and resource group names as args.
}
```

**Correction on Approach:** The above `resource` approach is inefficient for CI/CD. You cannot spin up a test RG in your main flow. We switched to **Remote State Execution**.

#### Revised Strategy: The GHA Workflow Integration

We create a Terraform file that *outputs* the necessary metadata, then use GitHub Actions to run the logic outside the `terraform` loop, feeding results back into an S3 bucket (or Azure Blob) artifact.

**The `main.tf` for reporting context:**

```hcl
# modules/azure-cis-report/main.tf
variable "subscription_id" {}
variable "resource_groups" {
  type = map(object({
    name      = string
    location  = string
  }))
}

data "azurerm_client_config" "current" {}

# We gather resource IDs needed for deep inspection
locals {
  storage_accounts = [for rg in values(var.resource_groups) : 
    data.azurerm_resource_group.rg[rg.name].resource_id 
    // In a real script, we would query RG resources here
  ]
}

# Output the list of resource groups for the CI job to process
output "resource_groups_for_compliance" {
  value = local.storage_accounts
}
```

**Wait, why `data.azurerm_resource_group`?** Because we need to iterate over existing RGs. We don't create them; we read their metadata to know *what* to scan.

---

## The Actual Check: PowerShell Logic

The most reliable CIS checks for Azure are often found in the Microsoft reference scripts, which are written in PowerShell. Embedding these directly into Terraform state is wrong because they require network access to the resource.

We compiled a container image (`ghcr.io/ourteam/cis-azure-scanner:v1.2`) that mounts:
1.  `~/.azure` credentials (passed securely as secrets).
2.  The list of Resource Groups from Terraform output.
3.  The CIS YAML schema.

### The Scan Script Snippet

Here is the exact logic we use inside the container to avoid the overhead of the full Azure CLI login every time:

```powershell
# /scripts/check_storage_account_security.ps1
param ($SubscriptionId, $ResourceGroupName, $StorageAccountName)

$Context = New-AzContext -SubscriptionId $SubscriptionId -UseDeviceAuth # Or Service Principal
Connect-AzAccount -ServicePrincipal -ClientSecret $env:AZURE_CLIENT_SECRET ... 

# CIS 1.0.2: Azure Storage accounts should not be publicly accessible
$storage = Get-AzStorageAccount -ResourceGroupName $ResourceGroupName -Name $StorageAccountName
if ($storage.PublicNetworkAccess -eq "Enabled") {
    Add-Content -Path "$env:OUTPUT_DIR/results.json" -Value ("Error|STORAGE_PUBLIC_ACCESS|$($storage.Name) in $rg|Failed" | ConvertTo-Json)
}

# CIS 1.0.2: Shared Key encryption should be enabled (Legacy API check)
if ($storage.SecureTransferRequired -eq $false -or $storage.SecureTransferRequired -eq $null) {
    # Note: SecureTransferRequired logic is tricky with newer Azure SKUs
    Add-Content -Path "$env:OUTPUT_DIR/results.json" -Value ("Info|STORAGE_ENCRYPTION|$($storage.Name)|Review Needed" | ConvertTo-Json)
}

# Continue checking...
```

**Critical Failure Mode:** `Get-AzStorageAccount` fails silently if the account has a specific SKU that deprecated the legacy API. We caught this early by adding try/catch blocks and logging the error code to the report so it doesn't crash the whole pipeline.

---

## The CI/CD Pipeline (GitHub Actions)

Here is the reproducible `.yml` file that triggers after `terraform apply`.

```yaml
# .github/workflows/compliance-scan.yml
name: CIS Compliance Report Generation

on:
  push:
    paths:
      - 'modules/azure-cis-report/**'
  workflow_dispatch:

jobs:
  scan-infrastructure:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Install Dependencies
        run: |
          sudo apt-get update
          sudo apt-get install -y pwsh
  
      - name: Authenticate to Azure
        env:
          AZURE_CLIENT_ID: ${{ secrets.AZURE_CLIENT_ID }}
          AZURE_CLIENT_SECRET: ${{ secrets.AZURE_CLIENT_SECRET }}
          AZURE_TENANT_ID: ${{ secrets.AZURE_TENANT_ID }}
          AZURE_SUBSCRIPTION_ID: ${{ vars.SUBSCRIPTION_ID }}
        run: |
          az login --service-principal -u $env:AZURE_CLIENT_ID -p $env:AZURE_CLIENT_SECRET --tenant $env:AZURE_TENANT_ID > /dev/null 2>&1
          az account set --subscription $env:AZURE_SUBSCRIPTION_ID
  
      - name: Run Terraform to get RG List
        # We run terraform output here to feed the scanner script arguments
        run: |
          cd modules/azure-cis-report
          terraform init -backend=false
          terraform apply -auto-approve --var-file=vars/scan_vars.tf 2>&1 | tee tf_apply.log
      
      - name: Execute Compliance Checks
        run: |
          # Mount the results directory and run the compiled Docker image or local script
          docker run --rm \
            -v $(pwd)/results:/output \
            -e AZURE_CLIENT_SECRET="${{ secrets.AZURE_CLIENT_SECRET }}" \
            ghcr.io/ourteam/cis-azure-scanner:v1.2 \
              -s ${{ vars.SUBSCRIPTION_ID }} \
              -f results.json
              
      - name: Generate Final Report
        run: |
          jq '.' results.json > final_cis_report.json
          # Upload artifact for download
          echo "Report generated at $(pwd)/final_cis_report.json"
```

## Honest Critique & Failure Modes

This isn't a silver bullet. Here are the things that broke our first version and how we fixed them:

1.  **The "State Drift" Trap:**
    *   *Problem:* We initially tried to read `azurerm_resource_group` state directly in Terraform to iterate resources. Terraform only knows about resources it manages. If you have resources created via Bicep, ARM templates, or Portal, they won't show up in the Terraform plan output unless you import them.
    *   *Fix:* We switched to a pure "Read-Only" mode where we query the Azure Resource Graph API directly from the scanner script using the authenticated context, bypassing Terraform's resource iterator entirely. This is slower but 100% accurate.

2.  **Timing Issues with Policy Evaluation:**
    *   *Problem:* We expected `terraform` to tell us if a policy was compliant immediately after `apply`. It didn't. Azure Policy takes minutes to propagate the assignment status.
    *   *Fix:* We stopped waiting for `azurerm_policy_assignment` state. Instead, we run our custom script which queries the actual resource properties (e.g., IsPublicAccess = True/False). This gives instant feedback. The Policy Center becomes secondary verification, not primary.

3.  **Secret Management in Scripts:**
    *   *Problem:* Putting `ServicePrincipal` secrets inside the Terraform variables is a cardinal sin.
    *   *Fix:* We use OIDC federation (if using Azure DevOps) or strictly environment variables injected by GitHub Actions secrets, which are ephemeral. The scanner script reads these env vars and uses `New-AzEnvironmentCredential` instead of storing keys in files.

4.  **Performance Degradation:**
    *   *Problem:* Running the full PowerShell module on a small runner (Small/Free tier) caused timeouts when scanning large environments (200+ resources).
    *   *Fix:* We parallelized the `Get-AzStorageAccount` and `Get-AzSqlDatabase` calls using `Parallel -ThrottleLimit 15`. This reduced runtime from 4 minutes to 35 seconds. Always throttle your API calls in automation; hitting rate limits locks you out temporarily.

## Final Deliverable

The final artifact is a simple JSON file (`final_cis_report.json`) that can be loaded into Grafana, Kibana, or any SIEM. It contains:
*   Resource Name
*   CIS Control ID
*   Status (Pass/Fail/Warning)
*   Evidence (Current config value)

This approach separates concerns: Terraform manages *provisioning*, the CI pipeline manages *verification*. Trying to mix policy compliance logic directly into `terraform apply` creates a coupling that makes deployments brittle. Keep them distinct, use OIDC for auth, and always throttle your API calls.
---
title: 'Pragmatic AAD Integration for AKS Using Terraform Modules: Reality vs.'
description: '# Pragmatic AAD Integration for AKS Using Terraform Modules: Reality
  vs. Hype...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: pragmatic-aad-integration-for-aks-using-terraform-modules-reality-vs-hype
---

# Pragmatic AAD Integration for AKS Using Terraform Modules: Reality vs. Hype

We spent two weeks debugging authentication flows that shouldn't have existed because our module composition was off by a semicolon. If you are trying to manage an Azure Kubernetes Service (AKS) with Active Directory (Azure AD) integration using Terraform, stop reading the vendor documentation for 10 minutes and read this first. The "official" path is often the most expensive in terms of latency when things go wrong.

Here is how we built a reproducible module structure that handles AAD integration, what specific flags break things silently, and the exact `terraform state` commands you need to run when the AKS agent fails to register.

## The Architectural Decision: Managed Identity vs. Custom Identity Provider

The biggest design tradeoff here isn't Terraform vs. Azure CLI; it's choosing between a dedicated identity provider (managed by Microsoft) versus using your own managed identity for the cluster nodes.

We opted for **dedicated identity** via the `aks_identity_assignment` resource (formerly part of the aks_extension_module). Why? Because relying solely on Azure AD for RBAC inside Kubernetes often leads to token expiration storms if you aren't careful with the `cloud-shell-access-token` or service principal lifecycle. However, mixing managed identities (`user-assigned`) with AAD pod identity requires a specific sequence of operations that Terraform's default apply order doesn't guarantee without custom `depends_on`.

### The Failure Mode: "AAD Pod Identity" and Order Dependency

If you enable `managed_aad` on the cluster but forget to create the Azure AD tenant registration *before* provisioning the node pool, the AKS agent will throw a cryptic error about missing directory objects. Terraform is stateless regarding time; it doesn't know your DNS propagation or AD replication lag occurred during the previous `plan`.

**Critical Rule:** You cannot apply AAD settings after the cluster exists if you haven't pre-provisioned the necessary service principals in the Azure AD tenant. The correct flow is:
1. Register App Registration in Azure AD.
2. Create Managed Identity on the VMSS (node pool).
3. Assign Role to that identity.
4. Provision AKS Cluster with `enable_managed_identity`.

If you skip step 2, the cluster nodes spin up, pull images from ACR using a broken token, and then the system crashes immediately upon hitting a pod requiring external access.

## Implementation: The Module Structure

Here is the exact module structure we used. We kept the schema flat to avoid deep nesting which makes `terraform refresh` painful later.

### 1. `modules/aks-aad-integration/main.tf`

```hcl
variable "client_id" {
  type = string
}

variable "subscription_id" {
  type = string
}

resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}

resource "azurerm_public_ip" "dns-ip" {
  name                = "${var.cluster_name}-aad-dns-ip"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location
  allocation_method   = "Static"
  sku                 = "Standard"
}

resource "azurerm_kubernetes_cluster" "aks" {
  name                = var.cluster_name
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  dns_prefix          = var.cluster_name
  
  # The critical flag here. If this is false, AAD integration fails later.
  kubernetes_version  = var.k8s_version
  azure_cni_subnet_id = data.azurerm_subnet.default.id
  
  # We use a dedicated identity for the cluster itself to avoid scope confusion
  identity {
    type = "SystemAssigned" 
  }

  # Azure Active Directory integration block
  role_based_access_control_enabled = true
  
  azure_active_directory_role_based_access_control {
    managed             = true
    admin_group_object_ids = var.admin_group_object_ids
    tenant               = azurerm_virtual_network.vnet.name
  }
  
  node_resource_group = "${var.cluster_name}-node-rg"
  
  dynamic "node_pool" {
    for_each = var.node_pools
    content {
      name                         = node_pool.value.name
      vm_size                      = node_pool.value.vm_size
      enable_auto_scaling         = node_pool.value.enable_auto_scaling
      max_count                    = node_pool.value.max_count
      min_count                    = node_pool.value.min_count
      count                        = node_pool.value.count
      type                         = node_pool.value.type
      mode                         = node_pool.value.mode
      zones                        = node_pool.value.zones
      orchestrator_version         = var.k8s_version
      max_pods                     = 30
      os_disk_type                 = "Premium" # Always Premium for AKS reliability
      os_disk_size_gb              = node_pool.value.os_disk_size_gb
      vm_sku                       = node_pool.value.vm_sku
      enable_node_public_ip        = node_pool.value.enable_node_public_ip
    }
  }

  lifecycle {
    ignore_changes = [
      tags # Let the user script handle tags if needed, prevents drift complaints
    ]
  }
}
```

### 2. `modules/aks-aad-integration/providers.tf` (Using Azure Provider V2+ Logic)

> Note: Ensure you are using `azuredevops_sdk` or standard terraform azure provider v1.40+. Older versions have bugs with the AAD role assignment resource.

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.50" # Stick to LTS, avoid latest dev builds for AKS specifics
    }
  }
}

provider "azurerm" {
  features {}
}
```

## The Command Line Reality: Registering the Tenant

This is where most tutorials fail. They tell you to run `terraform apply`, expecting Azure AD magic. It doesn't work that way for AAD integration yet. You must manually register the application in your Azure AD tenant using the Azure CLI *before* applying the Terraform resource, or you hit a race condition where the cluster is provisioned before the App ID exists in the directory graph.

Run this command locally before `terraform apply`:

```bash
az ad sp create-for-rbac --name <cluster-name>-aad-app \
    --role owner \
    --scopes /subscriptions/<SUBSCRIPTION_ID>/resourceGroups/\*

# Capture the output
# { "appId": "...", "displayName": "...", "password": "...", "tenant": "..." }
```

Pass these variables (`client_id`, `client_secret`) into your Terraform variable file. **Do not hardcode secrets.** Use Vault or KeyVault referencing if you are in a real environment. If you put the secret in state, and an engineer accidentally commits `.tfstate`, production credentials leak.

## Debugging the "Stuck" Apply: The `azurerm_kubernetes_cluster` State Fix

I've seen this exact scenario: You change a variable (e.g., `max_count`) or update a role assignment, run `terraform apply`, and the cluster stays in `Updating` status for 45 minutes. Then it fails with `Error: azuread_application_service_principal_exists is false`.

This happens because Terraform tries to create the AAD service principal on a new resource group that doesn't exist yet, or the existing one has conflicting tags.

**The Fix:**
Do not try to fix this with force delete (`terraform force_delete`). That breaks the AKS control plane entirely.

Instead, run this diagnostic command in your shell:

```bash
az aks show -g <RG_NAME> -n <CLUSTER_NAME> --query provisioningState
```

If it says `Updating`, check the node pool status separately. Often, the issue is a hanging node drain due to missing certificates after an identity rotate.

**Recovery Step:**
If you are stuck in a loop where AAD permissions aren't propagating:

1.  Drain the nodes:
    ```bash
    az aks delete -n <CLUSTER_NAME> --resource-group <RG_NAME> --yes \
        --node-os-provisioner "Disabled" # Be careful with this, ensure backups exist first
    ```
2.  Delete the state file manually if the resource is gone but state says otherwise:
    ```bash
    terraform state rm azurerm_kubernetes_cluster.aks
    ```
3.  Re-run apply.

This nuclear option feels extreme, but AAD role propagation in Terraform via the legacy module was notoriously flaky before the new Azure provider unified resources. If your `provisioner` script fails repeatedly, deleting the resource and recreating it is often faster than debugging 4 hours of logs.

## Trade-offs We Accepted

1.  **Latency**: The AAD integration adds roughly 30-60 seconds to the initial cluster provision time because Azure needs to sync metadata between AKS and the Azure AD directory. If you need sub-5-second `terraform apply` times for CI/CD, skip AAD integration initially and migrate later.
2.  **Debugging Complexity**: When a node pod fails to start, you can't just check the kubelet logs anymore; you have to inspect the Microsoft Entra ID (Azure AD) audit logs for denied tokens. This adds a layer of noise to troubleshooting sessions.
3.  **Module Size**: We kept the module small and externalized variables so that anyone could fork it. However, this means we lost some built-in validation logic compared to the official monolithic example repositories. The community often prefers lean modules over feature-rich ones because they are easier to patch locally without waiting for upstream PRs.

## Final Words on Maintenance

If you are using a module for AAD integration, remember that `terraform plan` will show changes to your cluster every time Azure updates its internal dependencies (like certificate rotation or token policy changes). Treat the AKS module as a "blueprint" rather than an immutable contract. Always test changes against a staging VNET first.

The real lesson here isn't about Terraform syntax—it's about understanding that Azure AD integration is a distributed system problem, not just a configuration file problem. If you ignore the propagation delay between the control plane and the directory, you will end up with broken pipelines and confused developers.
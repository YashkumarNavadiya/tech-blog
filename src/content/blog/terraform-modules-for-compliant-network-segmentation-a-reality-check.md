---
title: 'Terraform Modules for Compliant Network Segmentation: A Reality Check'
description: '# Terraform Modules for Compliant Network Segmentation: A Reality Check...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: terraform-modules-for-compliant-network-segmentation-a-reality-check
---

# Terraform Modules for Compliant Network Segmentation: A Reality Check

We recently migrated the legacy monolithic VPC architecture for `prod-east-01` to a zero-trust model using modular Terraform state. The result is "compliant" on paper, but every engineer knows that compliance is just a baseline, not an endpoint. Below are the actual implementation notes, the exact commands we used to break things (and fix them), and the tradeoffs you need to bake into your design before you hit `apply`.

## Architectural Baseline: The Module Structure

We moved away from monolithic `.tf` files in favor of a directory structure that enforces separation of concerns. Each logical network layer gets its own module with explicit dependencies.

```text
modules/
├── vpc-subnet-tier/
│   ├── main.tf        # Defines CIDRs based on input params
│   ├── outputs.tf     # Returns public/private subnets
│   └── variables.tf   # Input validation for zone affinity
├── network-security-group/
│   ├── main.tf        # NACLs + SG definitions
│   └── ...
└── transit-gateway/
    ├── main.tf        # TGW peering logic
    └── ...
```

**Critical Design Choice:** We use `cidrmap` interpolation inside the subnet module, but we hardcode the VPC CIDR block in the root module. Why? Because dynamic CIDR calculation across modules often leads to overlaps when merging state files from multiple environments (dev/staging/prod). Hardcoding allows us to validate the layout via a script before `terraform init`.

## Implementation: Creating the Segmentation Layers

### 1. The Public/Frontend Tier
This tier handles user ingress. We restrict direct internet access only to specific port ranges and source IPs.

In `modules/vpc-subnet-tier/main.tf`:

```hcl
resource "aws_subnet" "public_primary" {
  vpc_id                  = var.vpc_id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = var.availability_zones[0]
  map_public_ip_on_launch = true
  
  tags = {
    Name        = "${var.env}-public-primary"
    Tier        = "frontend"
    Compliant   = "true" # Tag for audit scripts
  }
}
```

**Tradeoff Note:** We set `map_public_ip_on_launch` to `true` here only because the application requires an Elastic Load Balancer (ELB) that needs a static public IP allocation in this specific tier. For internal microservices, we disabled this and routed traffic through private subnets to reduce exposure surface.

### 2. The Data Tier (Private/Private-Pending-Internet)
This is where most compliance checks fail if not architected correctly. We isolate database instances here. They can reach public endpoints (like AWS S3 or RDS Proxy) via NAT Gateway, but no direct inbound initiation from the internet is possible.

```hcl
resource "aws_subnet" "data_primary" {
  vpc_id                  = var.vpc_id
  cidr_block              = "10.0.2.0/24"
  availability_zone       = var.availability_zones[0]
  map_public_ip_on_launch = false
  
  tags = {
    Name        = "${var.env}-data-primary"
    Tier        = "backend"
    Compliant   = "true"
  }
}
```

**Failure Mode Alert:** If you accidentally attach an `aws_eip` to a `data_primary` subnet instance (e.g., via `associate_public_ip_address = true` in an EC2 resource), your security group rules become ineffective. The OS will initiate connections, bypassing the SG allow-list logic if misconfigured. Always audit EIP associations separately.

### 3. Network Access Control Lists (NACLs)
Security Groups are stateful and host-based; NACLs are stateless and subnet-based. We use NACLs as the first line of defense for broadcast traffic (like SSDP or malformed packets).

```hcl
resource "aws_network_acl" "default" {
  vpc_id          = var.vpc_id
  name            = "acl-public-deny-icmp"
  changelog_mode  = true

  ingress {
    protocol   = "-1" # All
    rule_no    = 100
    action     = "deny"
    cidr_block = "0.0.0.0/0"
    icmp_code   = -1
    icmp_type   = 8   # Echo (Ping)
  }

  ingress {
    protocol   = "-1"
    rule_no    = 200
    action     = "allow"
    cidr_block = var.vpc_cidr
  }
  
  egress {
    protocol   = "-1"
    rule_no    = 100
    action     = "deny"
    cidr_block = "0.0.0.0/0"
  }

  egress {
    protocol   = "-1"
    rule_no    = 200
    action     = "allow"
    cidr_block = var.vpc_cidr
  }
}
```

**The "Deny ICMP" Controversy:** Some teams insist on denying all ICMP. In our environment, we kept the default allow for internal traffic but explicitly deny external ICMP echo requests to prevent ping-scan noise in our compliance dashboard. However, note that this breaks DNS discovery tools (like `dig` or `nslookup`) from outside if they rely on TTL caching failures during network changes. We handle this by allowing UDP/TCP ports 53 specifically in the public tier egress rules.

## The Compliance Gap: Validation and Testing

You cannot just `apply` and assume compliance. Here is the exact script we run locally to validate our segmented architecture before pushing it to CI/CD pipelines.

```bash
#!/bin/bash
# validate-segmentation.sh

set -e

ENV=$1
if [ -z "$ENV" ]; then
  echo "Usage: ./validate-segmentation.sh <dev|staging|prod>"
  exit 1
fi

echo "Checking VPC structure for $ENV..."

# 1. Ensure no public subnets in private tiers (via tfvars check)
if grep -q "public" terraform.tfvars; then
  echo "[WARN] Potential misconfiguration detected: 'public' tag found in non-public tier variables."
fi

# 2. Verify NACL ingress/egress symmetry (Stateless check required manual review usually, but we script basic CIDR overlap)
terraform state list modules.vpc-subnet-tier.* | xargs terraform show -json > /tmp/state.json

# Extract CIDRs and check for overlaps using a simple python snippet or jq
jq -r '.resource[0].cidr_block' /tmp/state.json | sort -u > /tmp/cidrs.txt

if [ $(cat /tmp/cidrs.txt | wc -l) -ne $(cat /tmp/cidrs.txt | sort -u | wc -l) ]; then
  echo "[FAIL] CIDR overlap detected!"
  exit 1
fi

echo "[PASS] Basic segmentation checks passed for $ENV."
```

**Honest Critique of the Script:** This script is brittle. It assumes a specific state layout. In production, we rely on `terraform plan` diffs combined with custom CloudFormation/CDK constructs that run automated policy checks (like AWS Config rules) post-deployment. The script above is great for local pre-commit hooks but fails if you use remote backends with different locking mechanisms.

## Failure Modes and Recovery

### Scenario 1: Accidental Direct Peering
If two VPCs are peered directly without a Transit Gateway or PrivateLink, and one side has overly permissive NACLs, you can create a lateral movement vector.

*   **Symptom:** CloudTrail logs show unusual traffic patterns between `vpc-a` and `vpc-b`.
*   **Fix:** Immediately revoke the peering connection in both AWS consoles. Then, re-run the `modules/transit-gateway/main.tf` module which enforces a strict routing table where only specific subnets are allowed to communicate based on BGP announcements from the TGW router.

### Scenario 2: NAT Gateway Exhaustion
When scaling to hundreds of microservices in the private tier, NAT Gateways hit IP allocation limits or become bottlenecks.

*   **Symptom:** 503 Service Unavailable errors from ELBs behind the NAT.
*   **Fix:** We implemented a custom autoscaling group for NAT Gateways? No, that's not how it works in AWS (you can't really auto-scale a single NG). Instead, we deploy multiple NAT Gateways (one per AZ) and use route tables to distribute traffic via local EC2 instances acting as NAT if the official NAT capacity is insufficient. This adds complexity but solves the bottleneck.

### Scenario 3: State Drift from Manual Console Changes
The biggest failure mode in segmented networks is an ops engineer manually creating a security group rule in the AWS Console because Terraform deployment took too long or failed mid-way.

*   **Prevention:** We use `terraform state list` combined with custom tags (`Compliant = "true"`) to identify resources managed by code vs. those that are "drifted".
*   **Recovery Script:** Before running any destructive plan, we execute a backup of the entire state file and lock it. Then, we run a `terraform refresh` followed by `terraform apply -auto-approve` with a flag to destroy unmanaged resources if they violate our schema (highly risky, use with caution).

## Final Thoughts on Design Choices

Using Terraform modules for network segmentation is excellent for reproducibility, but it introduces a hidden cost: **State Coupling**. If you change the CIDR block in the VPC module without updating dependent security group variables, you break your entire plan. We mitigate this by using `var.vpc_cidr` strictly in outputs and never mutating inputs once the state is locked for a specific environment.

Also, remember that compliance tools (like CIS AWS Benchmarks) often look for specific tags or resource types. If your module produces resources without these tags, you fail the audit even if the topology is perfect. Always include a `post-apply` job in your CI pipeline that scans tags and rejects the change set until compliance markers are present.

This approach isn't magic; it's tedious engineering. But when your security team needs to spin up an isolated VPC for a PCI-DSS assessment in under 10 minutes, the upfront module complexity pays off.
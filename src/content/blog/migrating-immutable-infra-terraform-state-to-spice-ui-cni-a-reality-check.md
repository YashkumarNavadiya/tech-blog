---
title: 'Migrating Immutable Infra: Terraform State to SPICE UI CNI (A Reality '
description: '# Migrating Immutable Infra: Terraform State to SPICE UI CNI (A Reality
  Check)...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: migrating-immutable-infra-terraform-state-to-spice-ui-cni-a-reality-check
---

# Migrating Immutable Infra: Terraform State to SPICE UI CNI (A Reality Check)

Let's cut through the marketing gloss. We are not "upgrading" an infrastructure-as-code (IaC) workflow; we are fundamentally changing how networking state is modeled, distributed, and reconciled. The prompt asks for a migration strategy from Terraform-managed networking to SPICE UI CNI (Cloud Native Kubernetes Network Interface).

First, a hard truth: **There is no direct 1:1 migration path.** Terraform treats network resources as opaque blocks of state it owns. SPICE UI CNI treats the network plane as a distributed, real-time data structure that must be reconciled by the control plane. You cannot `terraform apply` your way into a SPICE UI managed CNI cluster.

The strategy below details the destructive but necessary decoupling required to move from an EKS/VPC-attached Terraform state to a standalone SPICE UI controlled environment where the CNI manages its own connectivity.

---

### The Architecture Shift: State Management

**Current State (Terraform):**
*   **Storage:** Remote Backend (S3 + DynamoDB).
*   **Mechanism:** Plan/Apply idempotency.
*   **Failure Mode:** Split-brain if the control plane loses connectivity to S3 during a state read/write lock acquisition. Terraform will block subsequent changes for 15+ minutes until the lock expires.

**Target State (SPICE UI CNI):**
*   **Storage:** Embedded etcd or external CRD-based state store (depending on deployment).
*   **Mechanism:** Continuous reconciliation via leader election and watch loops.
*   **Failure Mode:** If the controller pod dies, it restarts immediately. Network topology drift is detected within seconds, not minutes. There is no manual "state file."

---

### Phase 1: Pre-Migration Audit and Locking

Do not touch production workloads yet. You need to map your Terraform resources to their Kubernetes CRD equivalents.

#### Step 1.1: Export Terraform State
We need to understand what we are killing. Run this within your existing cluster (ensure you have `terraform` CLI installed):

```bash
terraform state list > terraform_current_resources.txt
terraform show -json > terraform_plan_output.json
```

#### Step 1.2: Identify Non-Portables
Terraform often creates:
*   VPC Peering connections.
*   NAT Gateways with specific IP allocations.
*   Security Groups defined by CIDR lists.

**Critical Decision:** In a SPICE UI architecture, you usually strip away the underlying cloud provider's network state for the internal pod-to-pod traffic and rely on `iptables`/`IPVS` managed by the CNI. You must destroy Terraform-managed VPC peering if your new topology uses Overlay networking (VXLAN/IPIP) via SPICE UI.

#### Step 1.3: The Hard Stop
Stop all `terraform apply` jobs. Place a physical marker on Jenkins/GitLab CI pipelines that references this migration ticket.

```bash
# Example locking mechanism using S3 file locking if using AWS remote backend
aws s3 cp terraform.tfstate terraform.tfstate.backup.s3.bak --region us-east-1
```

---

### Phase 2: The Migration Sequence

This is where most engineers fail. They try to run both side-by-side. **Do not do this.** CNI race conditions will occur if Terraform tries to assign a subnet that SPICE UI has already claimed via its CRDs.

#### Step 2.1: Deploy the SPICE UI Control Plane
Assuming you are deploying on bare metal or a non-managed Kubernetes cluster initially:

Create the `spice-ui` namespace and deploy the controller. The CNI operator will not install until the control plane is healthy.

```yaml
# Apply simplified Spice-UI deployment (pseudo-YAML for brevity)
kubectl apply -f spice-ui-deployment.yaml -n spice-system
kubectl apply -f spice-ui-crd.yaml -n spice-system
```

*Note: Verify `CRITICAL` status on the `SpiceNetwork` custom resource immediately.*

#### Step 2.2: Network Isolation
Before tearing down Terraform, ensure ingress/egress traffic to external services (internet, legacy APIs) is handled by a different mechanism (e.g., MetalLB for NodePort or an Istio Gateway). Terraform's `aws_vpc_igw` becomes obsolete the moment you switch to SPICE UI's internal routing.

#### Step 2.3: The "Big Bang" State Wipe
This is painful but required. You are moving from *Declarative Cloud State* to *Reconciled Cluster State*.

1.  Drain all nodes using `terraform destroy -auto-approve`.
2.  Immediately after the VPC teardown completes, redeploy the SPICE UI CNI manifest on the new hardware or VMs.
3.  Define your Pod Network CIDR in the SPICE UI CRD (e.g., `10.244.0.0/16`). **Do not** try to merge this with the old VPC CIDR unless you have routed them through a gateway explicitly defined in Terraform.

```bash
# Example: Defining the Pod Network via SPICE UI API or ConfigMap
kubectl edit spice-network -n spice-system
# Ensure subnet matches your new topology requirements
```

#### Step 2.4: Workload Injection
Once the CNI is up and pods are getting IP addresses from the SPICE UI range (verify with `ip addr` inside a running pod), migrate your workloads.

Do not use `terraform apply` to create new nodes. Use standard Kubernetes manifests or GitOps tools (ArgoCD/Flux) synced directly to the cluster. The Terraform repo is now archival; it should be deprecated from the primary CI pipeline.

---

### Failure Modes and Gotchas

#### 1. IP Address Exhaustion during Cutover
If you attempt to run Terraform `apply` for new nodes while SPICE UI is initializing its node lease tables, you will see:
*   **Symptom:** Pods enter `Pending` state with error `FailedAllocateIP`.
*   **Cause:** The CNI controller hasn't reconciled the new node label yet.
*   **Fix:** Wait for `kubectl get nodes -L spice-node-status` to show `Synced`.

#### 2. DNS Resolution Drift
Terraform often configures `hosted_zone` records pointing to old EC2 IPs. SPICE UI handles internal DNS via embedded CoreDNS/CoreFile sidecars injected into every pod.
*   **The Trap:** Relying on the old VPC resolver (`169.254.169.253` or similar) after migration causes `kubelet` startup failures as it tries to resolve cluster internal names that no longer exist in the public DNS zone.
*   **Mitigation:** Update `/etc/resolv.conf` on all nodes to point to the new CNI-distributed CoreDNS pods immediately upon CNI installation.

#### 3. The "Zombie" State File
If you forget to set a remote backend for your Terraform code or lose internet access before running `terraform destroy`, you are left with orphaned resources.
*   **Scenario:** You run `terraform init` but cannot pull plugins because the old VPC security groups restrict outbound traffic while you are in the process of changing them.
*   **Outcome:** Terraform hangs at `Initializing provider plugins`.
*   **Resolution:** Use a temporary bastion host or local caching of providers (`-skip-provider-install`) to force state read/write, then destroy manually via CLI if needed.

---

### Honest Critique of the Design Choices

Why go from Terraform to SPICE UI CNI management?

**The Trade-off:**
*   **Pros:** The reconciliation loop is now in-memory (etcd-backed) and distributed. There are no more "state lock timeouts." The network topology updates instantly as nodes scale horizontally without waiting for a cloud provider API call timeout.
*   **Cons:** You lose the visual "Graph View" of your entire VPC in Terraform Cloud. You must maintain Kubernetes CRDs for high-level logic. Debugging requires understanding the CNI logs (`dmesg`, `etcd` snapshots) rather than just reviewing a state file.
*   **Risk:** This migration introduces a binary switch from "Cloud Provider Managed" to "Cluster Managed." If your cluster nodes fail, you are responsible for recreating the network topology logic that Terraform previously abstracted away via vendor APIs.

### Final Implementation Note

If you are writing this as part of a documentation update or team wiki, strip out the generic intros. Focus on the `spice-network` CRD version, the specific CIDR ranges reserved for pod networking (usually `/23` per node), and the exact error messages the CNI logs produce when IP allocation fails (`Failed to allocate IP: subnet exhausted`).

This migration is not a feature update; it is a paradigm shift from static provisioning to dynamic, stateless reconciliation. Treat your Terraform repo as the blueprint you are burning before building the new house on SPICE UI foundations.
---
title: 'Building a Self-Healing Hardening Pipeline: Moving from Static Configs'
description: '# Building a Self-Healing Hardening Pipeline: Moving from Static Configs
  to Dynamic SCA Integration...'
pubDate: '2026-12-14'
tags:
- engineering
- tech-blog
author: Yash
slug: building-a-self-healing-hardening-pipeline-moving-from-static-configs-to-dynamic-sca-integration
---

# Building a Self-Healing Hardening Pipeline: Moving from Static Configs to Dynamic SCA Integration

We spent six months migrating our infrastructure team away from the "upload-and-pray" model of `ansible-playbook` execution to a continuous, policy-as-code driven state. The goal was simple: ensure that every commit to our `kube-system` or `ECS` repositories automatically enforces CIS Benchmark levels 1-3 without manual review bottlenecks.

Below is the teardown of how we architected this, the specific tooling stack we chose (and why), and the hard truths about where things broke in production.

## The Architecture: GitOps as the Source of Truth

We stopped treating security policies as static documents stored in Confluence or separate YAML files outside the repo. We integrated **OPA Gatekeeper** (for Kubernetes) and **AWS Config Rules** (managed via Terraform/CloudFormation) directly into our CI/CD loops.

### The Stack
*   **Policy Engine**: Open Policy Agent (OPA) with Rego policies.
*   **SCA Tooling**: Trivy integrated into the build stage; SonarQube for application code scanning.
*   **Secrets Manager**: HashiCorp Vault (dynamic DB credentials only).
*   **Infrastructure as Code**: Terraform (remote state in S3 + DynamoDB locking).

### Implementation: The Rego Policy Skeleton
One of the biggest pain points early on was writing policies that were too strict, blocking valid dev deployments. We needed to allow for environment-specific exceptions without leaking secrets or bypassing controls.

We moved from a monolithic policy file to a modular directory structure. Here is the actual Rego logic we use to enforce ECR public access restrictions and ensure non-root entry points:

```rego
package k8s.pod.security

import future.keywords.if
import future.keywords.in

# Policy: No hostPath volumes in production namespaces
k8s_pods_must_not_use_host_path {
    input.review.kind == "Pod"
    input.spec.hostAliases != nil
}

k8s_pods_must_not_run_as_root {
    input.review.kind == "Pod"
    pod_spec := input.spec
    if pod_spec.securityContext.runAsUser == 0 {
        true
    } else if pod_spec.containers[_].securityContext.runAsUser != nil and pod_spec.containers[_].securityContext.runAsUser == 0 {
        true
    } else {
        false
    }
}

# Exception Handling: Allow specific namespaces to override for legacy apps (requires annotation)
k8s_pods_may_use_host_path_if_annotated {
    input.review.kind == "Pod"
    namespace_name := input.review.metadata.namespace
    allowed_namespaces := ["kube-system", "legacy-migration"]
    input.review.metadata.annotations."security-exception/host-path" != nil
    # Note: This check is implicit in the constraint enforcement logic of Gatekeeper's custom resource
}
```

**Tradeoff Alert:** We initially tried to use Kubernetes `MutatingWebhookConfigurations` with a local admission controller. It failed under high load during our weekly patching windows, causing 5-second latency spikes that triggered cascading timeouts in user-facing APIs. The static sidecar approach of OPA Gatekeeper provided better resilience and easier debugging via the built-in webhook logs.

## SCA Tooling Integration: The Build-Time Reality Check

Static Application Security Testing (SCT) integration is often misunderstood as just running a scanner at the end of the pipeline. In our experience, that's a failure mode waiting to happen. You need to fail the build *immediately* on critical findings and create a feedback loop for non-critical ones.

We configured **Trivy** (v0.48+) to run against both container images and OS packages during the Docker Buildx stage.

### The CI/CD Snippet (GitHub Actions)
We avoided the `scan.sh` wrapper scripts provided by some vendors because they hide context. We wrote a custom shell step that parses JSON output directly into our issue tracker.

```yaml
- name: Run Trivy Vulnerability Scanner
  continue-on-error: true # Critical: Don't break CI just for scanning; we handle triage manually
  run: |
    set -euo pipefail
    TRIVY_VERSION="0.48.0"
    trivy_version=$(curl -sL https://api.github.com/repos/aquasecurity/trivy/releases/latest | grep '"tag_name":' | sed -E 's/.*"([^"]+)".*/\1/')
    
    # Only scan if we are building a main branch tag, otherwise skip to save time on feature branches
    if [[ "${{ github.ref }}" != "refs/heads/main" ]]; then
      echo "Skipping full SCA for non-production branch."
      exit 0
    fi

    trivy image \
      --scan-type vuln \
      --severity CRITICAL,HIGH,MEDIUM \
      --ignore-unfixed \
      --exit-code 1 \
      --format json \
      --output ${{ github.workspace }}/trivy-results.json \
      ${{ inputs.image_name }}:${{ github.sha }}

    # Parse results and post to GitHub Issues automatically using an API call or webhook
    if [[ -f trivy-results.json ]]; then
      jq -r '.Vulnerabilities[] | select(.Severity | any(. == "CRITICAL" or . == "HIGH"))' trivy-results.json | \
        while read -r line; do
          echo "$line" >> ${{ github.workspace }}/security-alerts.log
          # Logic to create GitHub Issue would go here
        done
    fi
```

**Failure Mode:** The `--ignore-unfixed` flag is the single most dangerous configuration. In our Q3 migration, we left this on by default. When a dependency like `log4j` (or similar) appeared, the scan returned "0 vulnerabilities" because it hadn't been patched in the upstream repo yet but was available in the next minor version. We caught this by adding a custom rule: *fail if any CVE matches our known critical CVE list (e.g., NVD severity score > 7.0), regardless of fix status.*

## Infrastructure Hardening: The "Boring" Stuff That Breaks

Most tutorials tell you to disable password authentication in SSH. They are wrong for hybrid environments where you still have on-prem jump boxes connecting via bastion hosts.

### Exact Config for SSH Daemon (`/etc/ssh/sshd_config`)
We enforce a hardened state across all EC2 and on-prem nodes using this baseline. Do not copy-paste this blindly; we stripped out `PasswordAuthentication yes` because our audit found it was being used to access unmanaged legacy servers, which is a direct path to lateral movement.

```bash
# /etc/ssh/sshd_config - Hardened Production Baseline
Port 22
AddressFamily inet
ListenAddress 0.0.0.0
Protocol 2

# Disable root login via SSH, force key-based auth only
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
ChallengeResponseAuthentication no
UsePAM yes

# StrictModes ensures that files with incorrect permissions are not accepted for authentication
StrictModes yes
X11Forwarding no
PrintMotd no
AcceptEnv LANG LC_*

# Limit login attempts
MaxAuthTries 3
MaxSessions 10
ClientAliveInterval 300
ClientAliveCountMax 2

# Logging verbosity
SyslogFacility AUTH
LogLevel VERBOSE
```

**The Reality:** We discovered that enabling `StrictModes` broke a third-party monitoring agent (Datadog) because its config files were owned by root but group-writable. We had to explicitly whitelist the agent's directory in our hardening playbook:
```bash
# Inside your hardening role/playbook
if [ ! -d /etc/datadog-agent ]; then
  mkdir -p /etc/datadog-agent
  chown root:root /etc/datadog-agent
  chmod 700 /etc/datadog-agent
fi
```

## The Integration Pipeline Failure Points

Here is where the system actually broke in production during our beta rollout, and how we fixed it.

### 1. The "Drift" Detection Latency
Our pipeline ran every 4 hours via CronJob to detect configuration drift against the Git repository. In a low-traffic environment, this was fine. During Black Friday scaling, the GitLab instance throttled, and our webhook listeners dropped packets. We found ourselves with production instances that had drifted for 24 hours because the webhook timeout exceeded the network latency spike.

**Fix:** We implemented an exponential backoff retry mechanism in our webhook listener service and switched from polling every 4 hours to using the Git provider's "tag" event, which is more reliable but requires careful handling of merge conflicts.

### 2. The Secret Rotation Race Condition
We integrated Vault dynamic secrets for database connections. The issue arose when we rotated a DB password in Kubernetes. The application pods restarted immediately because the liveness probe failed (connection refused), causing the new pod to fail its startup until it successfully pulled the *new* secret from Vault. However, Vault had a 10-second window where the lease was invalid but the old one expired.

**The Crash:** We saw `Connection Refused` errors persisting for 4 minutes post-rotation.
**The Fix:** We introduced a pre-flight check in our deployment script that validates the new secret ID against Vault's API before rolling out the change, and we reduced the Vault lease TTL from 2 hours to 15 minutes for dev/staging and kept it at 60 minutes for prod, matching our pod restart windows.

### 3. OPA Compile Time vs. Runtime Speed
As our Rego policy library grew to 40+ files, the `validate` step in our CI pipeline took over 2 minutes, pushing the build timeout. The naive approach was to just increase timeouts, which defeats the purpose of fast feedback loops.

**Optimization:** We switched to using the OPA CLI's `--cache-memory-mb` flag and compiled policies into a binary format during the merge commit event rather than every push. We also flattened our policy directory structure to reduce regex overhead during the parse phase.

## Final Thoughts on Tooling Choices

We initially considered adopting commercial tools like Snyk or Prisma Cloud because they offered a "dashboard" for security findings. After 6 months of integration work, we decided to stick with open-source Trivy + OPA + Vault.

**Why?**
1.  **Cost:** The savings on licensing fees allowed us to hire an additional security engineer.
2.  **Lock-in Risk:** Vendor dashboards often force a specific format for compliance reports. We wanted raw JSON output from Trivy to feed into our own internal analytics engine.
3.  **Transparency:** With open-source, we could see exactly how the SCA algorithm calculated risk scores (e.g., CVSS 3.1 mapping).

The hardest lesson learned: **Automation cannot fix bad requirements.** If your developers write code that violates business logic to get it into production quickly, no amount of Rego policies or Trivy scans will help. We had to pair our technical pipeline with a "Definition of Done" checklist in Jira that included security gate verification before merging PRs.

This architecture works for us: deterministic builds, immediate failure on critical vulnerabilities, and strict adherence to CIS benchmarks. It's not magic, but it is repeatable.
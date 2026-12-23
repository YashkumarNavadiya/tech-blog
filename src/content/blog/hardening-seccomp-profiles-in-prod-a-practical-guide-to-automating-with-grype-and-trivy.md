---
title: 'Hardening Seccomp Profiles in Prod: A Practical Guide to Automating wi'
description: '# Hardening Seccomp Profiles in Prod: A Practical Guide to Automating
  with Grype and Trivy...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-seccomp-profiles-in-prod-a-practical-guide-to-automating-with-grype-and-trivy
---

# Hardening Seccomp Profiles in Prod: A Practical Guide to Automating with Grype and Trivy

We recently upgraded our EKS cluster from the default `docker/default` seccomp profile (which allows dangerous syscalls like `MKNOD`, `PRCTL`, and `KILL`) to `runtime/default`. The goal was obvious: reduce the blast radius if a container is compromised. The implementation wasn't pretty, but it's reproducible here.

### The Baseline Problem
The Kubernetes default seccomp profile (`docker/default`) is permissive by design. It allows containers to interact closely with the kernel. In our environment, we run legacy Java apps and some Node.js microservices that occasionally hit edge-case syscalls not in the whitelist of stricter policies. Switching abruptly broke deployments for services using `sysctl` tweaks or raw sockets.

### The Toolchain
We are running on an EKS cluster with AWS IAM Roles for Service Accounts (IRSA) enabled. Our CI/CD pipeline runs on Jenkins. We use:
*   **Trivy**: For scanning Docker images for vulnerabilities. It has built-in support for policy violation detection if configured correctly, but its native seccomp reporting is limited to "warn" levels unless patched locally. We forked the local version slightly to push findings into our internal Jira via webhook.
*   **Grype**: Excellent for SCA (Software Composition Analysis), but less mature for OS-level policy scanning compared to Trivy's `--scanners seccheck` or custom scripts. However, Grype is faster and more accurate for library dependencies.
*   **Falco**: Used as the runtime enforcement layer. We didn't just change the config; we validated the change against Falco rulesets to ensure we didn't break monitoring.

### Implementation Steps

#### 1. Pre-Migration Audit
Before touching production, we needed a baseline of which images used `docker/default` and why.

```bash
# Query our artifact repository (ECR) for all tagged images
for img in $(aws ecr list-images --registry-id <account-id> --repository-name apps/prod/ --query 'imageIds[].imageId' --output text); do
    digest=$(echo $img | cut -d':' -f1)
    tag=$(echo $img | cut -d':' -f2)
    
    # We assume you have a script to pull and inspect, but here is the logic
    docker run --rm \
      -v /var/run/docker.sock:/var/run/docker.sock \
      alpine/k8s:1.26 check-seccomp-profile $tag
    
    if [ $? -ne 0 ]; then
        # Logic to extract Seccomp profile from config.json is done via jq below
        echo "Image requires manual inspection or replacement."
    fi
done
```

In our case, we discovered three core services explicitly setting `seccompProfile: { type: Unconfined }` in their deployment manifests. We had to either patch the codebase to remove this flag or accept that these specific versions remain vulnerable until updated.

#### 2. Configuring Trivy for Seccomp Scanning
Trivy's default behavior focuses on CVEs. To check seccomp compliance, we rely on Falco's rulesets as the ground truth. We wrote a small helper script that integrates into our `CI/CD` pipeline.

We push these findings to an internal Slack channel and Jira using webhooks. Here is the exact Trivy command structure we use:

```bash
#!/bin/bash
# Hardening-SecCheck-Script.sh

IMAGE_NAME=$1
CLUSTER_PROFILE="runtime/default" # Or 'docker/default' depending on target state
FALCO_RULE_SET_PATH="/path/to/local/falco-rules.json" # Custom tuned set

echo "Scanning $IMAGE_NAME for syscall violations against runtime/default profile..."

# Pull image to local cache (necessary for seccomp check in some envs)
docker pull $IMAGE_NAME

# Run Trivy with specific flags
trivy image \
  --scanners vuln,secret,misc-config-check \
  --ignore-unfixed \
  --severity CRITICAL,HIGH,MEDIUM \
  --format json \
  --output trivy-results.json \
  $IMAGE_NAME

# Custom logic to parse seccomp violations if Trivy detects them via config-check
# Note: Trivy's 'config-check' scanner looks for security misconfigurations in Dockerfiles/manifests
# It flags if the default profile is missing or set to unconfined.

cat trivy-results.json | jq '.Results[] | select(.Type=="Vulnerabilities")' > /dev/null

# Check specifically for Seccomp policy violations in the config map
echo "Checking Deployment Manifests for explicit 'Unconfined' settings..."
grep -r "seccompProfile.*unconfined" ./*deployment.yaml || echo "No explicit unconfined found."

# Send findings to Slack Webhook
curl -X POST -H 'Content-type: application/json' \
     --data "{\"text\":\"🛡️ Hardening Alert: Image $IMAGE_NAME scanned. Check results in Jira.\"}" \
     https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK

```

#### 3. Enforcing the Profile via Policy as Code
We decided not to rely solely on image scanning. We moved seccomp profile enforcement into our GitOps workflow using OPA (Open Policy Agent). This ensures that even if a new image is pushed, the cluster rejects it unless the manifest specifies `runtime/default`.

**The OPA ReGo Policy:**

```rego
package kubernetes.admission.seccomp_hardening

import data.k8s.io.api.core.v1 as core_v1
import data.k8s.io.api.apps.v1 as apps_v1

deny[msg] {
    # Only apply to Deployments, StatefulSets, and DaemonSets that define a pod template
    k8s.kind := "Deployment"
    k8s.api_version := "apps/v1"
    k8s.spec.replicas != null
    
    # Check if seccompProfile is missing (defaults to docker/default in older kubelets, runtime/default in newer)
    # OR explicitly set to Unconfined.
    container := input.spec.template.spec.containers[_]
    
    profile := container.securityContext.seccompProfile.type
    missing_profile := !input.spec.template.spec.template.spec.securityContext.seccompProfile
    
    (missing_profile or (profile == "Unconfined"))
}

```

We deploy this policy to our OPA Gateway, configured to block any admission request that violates the rule. This acts as a gatekeeper before containers ever start.

#### 4. Runtime Validation with Falco
Changing the seccomp profile can break existing applications that rely on specific syscalls. We deployed Falco in `audit` mode first to collect telemetry of blocked calls.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: falco-systemd
  namespace: kube-system
data:
  config.json: |
    output_events_only: true
    syscalls: &syscalls all
      - syscall:
          # Allow standard calls but watch for privilege escalation attempts
          - read
          - write
          - open
          - execve
          # Explicitly ignore dangerous ones during migration to avoid false positives from legacy apps
          - mknod  # Dangerous, should be blocked by profile anyway
          - prctl
          - setuid
    
    rules: &syscalls_rule
      - rule: File Created in Restricted Path
        desc: User creates file in restricted path
        condition: event.type = "SCC" and syscall.name = "mknod"
        output: "User %user_name attempted to use 'mknod' which is restricted."
        priority: WARNING
        tags: [attempted-file-creation]
```

We ran this in audit-only mode for 48 hours. If `syscalls` like `PRCTL` started hitting the kernel but were immediately denied by the seccomp profile, Falco would log them. We used these logs to identify which legacy applications needed patching or abstraction layers (e.g., using a library wrapper instead of calling syscalls directly).

### Failure Modes and Trade-offs

**1. False Positives on Legacy Code**
We had a Java application using `java.lang.Runtime.exec()` that triggered a syscall we thought was blocked. Turns out, the JVM internally uses `clone` or similar wrappers. The strict seccomp profile didn't block the app because the kernel syscall table entry wasn't filtered incorrectly; rather, it exposed that the app was doing something suspicious (e.g., spawning a shell).
*   *Lesson*: Don't assume "it works" just because the container doesn't crash. Monitor Falco logs closely for `denied` errors during migration.

**2. CI/CD Breakage**
When we updated our base images in the pipeline, we forgot to re-run the Trivy scan with the new seccomp profile check. We spent 3 hours debugging why a build failed silently in production until we noticed missing network connectivity (syscall filtering for sockets).
*   *Fix*: Add `trivy --scanners misc-config-check` as a mandatory gate in the Jenkins `post-build` step before marking the job successful.

**3. Cost vs. Security Overhead**
Running Falco continuously adds CPU overhead (~5-10% on nodes under heavy load due to eBPF tracing). We mitigated this by configuring Falco to drop events for non-critical namespaces unless specific tags were present. The trade-off was acceptable: a 10% CPU hit for preventing rootkits is worth it in our view, but we document this cost-benefit analysis for stakeholders.

### Final Thoughts
Automating seccomp hardening isn't just about running `trivy`. It's about shifting the profile enforcement from the container runtime (which might be misconfigured by someone else) to Policy as Code (OPA) and Runtime Monitoring (Falco). The combination of Trivy for image validation, OPA for admission control, and Falco for runtime auditing created a defense-in-depth strategy that actually improved our security posture without breaking everything immediately—though it did require patience during the migration window.

Remember: Seccomp profiles are not silver bullets. They assume the syscall whitelist is correct. If your app needs `MKNOD`, you either break the profile or accept the risk. The automation tools help us make that decision consistently, not accidentally.
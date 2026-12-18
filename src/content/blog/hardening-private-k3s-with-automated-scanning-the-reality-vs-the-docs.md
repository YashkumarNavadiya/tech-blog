---
title: 'Hardening Private K3s with Automated Scanning: The Reality vs. The Doc'
description: '# Hardening Private K3s with Automated Scanning: The Reality vs. The
  Docs...'
pubDate: '2026-12-18'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-private-k3s-with-automated-scanning-the-reality-vs-the-docs
---

# Hardening Private K3s with Automated Scanning: The Reality vs. The Docs

We've been running internal K3s clusters since 2022. Early on, we treated `kubeadm` as the holy grail of "write once, deploy everywhere" and ignored patching for three years until a CVE in a container runtime triggered an incident response drill. Since then, our workflow has shifted from "hope it works" to "automate, verify, and patch."

Here is how we implemented automated vulnerability scanning and patching for our private K3s infrastructure, the specific tools we chose, and where things broke when we weren't careful.

## Architecture Overview

Our environment consists of 3 nodes (2 worker, 1 control) behind a corporate firewall with no public internet access. We pull images from a Harbor registry that mirrors Docker Hub.

**The Stack:**
*   **Orchestrator:** K3s (`v1.28.x`)
*   **Vulnerability Scanner:** Trivy (integrated via CRDs or local scripts)
*   **Patch Workflow:** Argo Rollouts + Custom GitOps pipeline triggering on CVE severity thresholds.
*   **Runtime Security:** Falco (for runtime detection, not scanning).

### Why not Clair or Pydantic?
We evaluated Clair but found the maintenance overhead too high for a single-man ops team. We used Trivy because it runs natively in Go, integrates well with Kubernetes manifests, and handles both container image scanning and host filesystem scanning out of the box.

## Phase 1: Baseline Scanning & Registry Policy

### The Command: Scanning Images Before Promotion
We do not trust images pulled directly from Docker Hub into production. We write a pre-push hook or a CI/CD gate that runs Trivy against the image tag before it hits our internal Harbor mirror.

**Script logic (stored in `.github/scripts/trivy-gate.sh`):**

```bash
#!/bin/bash
set -euo pipefail

IMAGE_NAME="${1}" # e.g., myapp:v1.2
REGISTRY="${2:-harbor.internal.company.com}"

# If registry is local, ensure we are pulling from the tag that will be deployed
# We scan the image as it exists in our mirror to catch supply chain issues introduced by us
echo "Scanning ${IMAGE_NAME}..."

# Run Trivy with specific policies for private clusters
# --ignore-unfixed saves time if we know a CVE affects an upstream dependency but not our version
# --severity is critical/high only to avoid noise; low/medium often leads to alert fatigue in production
trivy image \
  --quiet \
  --security-checks vuln \
  --severity CRITICAL,HIGH \
  --output-form json \
  --exit-code 1 \
  ${REGISTRY}${IMAGE_NAME}

if [ $? -eq 0 ]; then
    echo "Scan passed. No critical/high vulnerabilities found."
    exit 0
else
    echo "Vulnerability check failed. Aborting push/deployment."
    exit 1
fi
```

**Failure Mode Note:** Trivy sometimes returns false positives if the image was built with a layer that contained a vulnerable tool installed only in a specific context, but later wiped. However, Trivy scans the *image layers*, not the running pod's memory. If your app uses `npm install` inside the container during build time, those package vulnerabilities will be flagged even if they aren't used at runtime. **Mitigation:** Use `.trivignore` files or filter by package manager type (e.g., exclude non-GOPATH binaries) if you know the vulnerability is irrelevant to your binary format.

## Phase 2: Host-Level Scanning (The K3s Reality Check)

This is where most tutorials fail. They tell you to scan the pods, but they forget the host OS. K3s runs on Linux kernels that need patching. If you don't patch the host kernel, a vulnerability in `kubeadm` or `containerd` can be exploited before a pod restarts the service.

**Implementation:**
We cannot rely solely on EBS snapshots (AWS) or ZFS rollback (Ubuntu/Debian). We need a scheduled scan of the underlying nodes.

**The Cron Job Approach (`/etc/cron.d/k3s-vuln-scan`):**

```bash
# Run every Friday at 02:00 AM
0 2 * * 5 /usr/local/bin/vuln-scan-host.sh > /var/log/vuln-scan.log 2>&1
```

**Script (`/usr/local/bin/vuln-scan-host.sh`):**

```bash
#!/bin/bash
# Note: We use trivy with --ignore-unfixed to respect our own patching schedule.
# If we have applied a security update manually, don't panic over unfixable old bugs.

echo "[$(date)] Starting host vulnerability scan"

# Scan the root filesystem
trivy fs / \
  --skip-dirs .git,node_modules,.cache \
  --severity CRITICAL,HIGH \
  --format table | tee -a /var/log/vuln-scan.log

# Check for outdated binaries that might not be caught by OS package managers
echo "Checking binary hashes against known vulnerable versions..."
trivy binary /usr/bin/kubelet /usr/bin/ctr --severity CRITICAL,HIGH

# If output contains vulnerabilities, send alert to PagerDuty/VictorOps
if [ -s /tmp/vuln-findings.txt ]; then
   curl -X POST https://hooks.pagerduty.com/... --data-binary @/tmp/vuln-findings.txt
fi
```

**Critique of this approach:** Running `trivy fs` on the host takes time. On a VM with minimal resources, this can spike CPU usage during peak hours. We schedule it at 02:00 AM for a reason. Also, scanning `/var/lib/rancher/k3s/agent` is dangerous if not careful, as it contains runtime artifacts.

## Phase 3: The Patching Workflow (GitOps with Argo)

When a high-severity CVE is detected on the host or a critical image in our registry, manual `apt upgrade` or `dnf upgrade` is too error-prone for K3s. We need to orchestrate the patch.

**Our Strategy:**
1.  **Node Patching:** Rebooting nodes breaks stateful apps and DNS caches. Instead, we use containerized patches where possible, but for OS security fixes, we must replace the node image.
2.  **Image Patching:** Repin the base image tag in our `helm-values.yaml` (or K3s manifest) to a patched version once our registry mirrors it.

**The Argo Rollout Config for Safe Updates:**

When updating worker nodes, we treat them as if they are part of a stateful service. We do not simply cordon and uncordon; we execute an in-place upgrade strategy using `patch-k3s.sh`.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: worker-node-patch-001
spec:
  replicas: 2
  strategy:
    canary:
      trafficRouting:
        # Assuming we have a sidecar or overlay network for gradual traffic shift
        # In pure K3s without load balancers, this usually means cordon -> patch -> uncordon.
        # We simulate this with Argo logic in our custom operator.
      steps:
      - setReplicaCount: 1
        pauseSteps:
        - duration: 2m
      # Apply the new node agent image or patch the OS via a provisioner
      - setReplicaCount: 2
```

**Real-World Failure:** We once tried to patch the host kernel and got stuck in "boot loop" due to a mismatched `initramfs` generation. K3s expects specific cgroup configurations (`systemd.cgroup-controller`). If you update the OS without updating the kubelet config, kubelet crashes immediately on boot.
*   **Solution:** Always verify `systemctl status kubelet` before uncordoning. If it fails with `Failed to load`, revert the OS upgrade instantly using a rescue ISO or cloud-init configuration.

## Handling Registry Mirroring and Supply Chain

A common pitfall in private clusters is relying on outdated mirrored images. Docker Hub updates an image tag every hour. Our internal Harbor might have a snapshot from 3 days ago.

**The Fix:**
We implemented a nightly reconciliation job that checks our manifest files (e.g., `values.yaml`) against the latest available version in our registry, but only if the digest matches a known-good hash. We pin images to digests (SHA256), not tags, in production:

```yaml
containerImage:
  name: myapp
  tag: sha256:<hash_from_registry_scan_results>
```

**Why this matters:** If someone pushes an image with a new tag `v1.5` that has a security patch but the underlying hash is different from our pinned version, we won't pull it unless we explicitly allow tag updates. Our CI/CD pipeline handles the digest swap when a security advisory hits CVE-YYYY-XXXX.

## Monitoring and Alerting

We use Prometheus to scrape the `trivy` metrics exporter (if available) or parse logs. We set up an alert rule:

```yaml
groups:
- name: vuln-alerts
  rules:
  - alert: HighSeverityVulnerabilityDetected
    expr: |
      increase(trivy_vuln_scan_duration_seconds[5m]) > 0 and 
      (trivy_vuln_count{severity="critical"} or trivy_vuln_count{severity="high"}) > 0
    for: 10m
    labels:
      severity: critical
    annotations:
      summary: "Critical vulnerability detected in cluster images"
```

**Important Caveat:** This alert will fire if a node dies and Trivy is trying to rescan. Ensure your query logic accounts for `status_code=0` (success) vs `status_code=1` (failure). In our case, we modified the script output to send a specific exit code that Prometheus can read via a custom job definition.

## Summary of Trade-offs

1.  **Granularity vs. Performance:** Scanning every image on every node change slows down deployments. We mitigate this by caching scan results in Redis or local disk for 24 hours and using `--ignore-unfixed` to avoid false alarms on dependencies we control.
2.  **Automation vs. Risk:** Fully automating patches (zero-touch) is risky for K3s because of the kernel dependency. We adopted a hybrid model: automated detection, but manual approval for OS patching steps, with an "emergency rollback" script ready in the `runbook` folder.
3.  **Supply Chain Integrity:** Mirroring registries adds latency to vulnerability data propagation. Our SLA is that we mirror critical security patches within 4 hours of upstream release. This requires active monitoring of CVE databases like NVD and mapping them to our internal registry metadata.

By combining Trivy for scanning, Argo for orchestration, and strict digests for images, we've reduced our mean time to patch (MTTP) from weeks to days without introducing instability. The key takeaway: Don't trust the OS update command blindly in a containerized environment; treat every node as a critical component of your cluster's attack surface.
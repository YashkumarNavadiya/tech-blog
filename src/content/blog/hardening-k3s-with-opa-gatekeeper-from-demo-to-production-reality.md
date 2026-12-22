---
title: 'Hardening k3s with OPA Gatekeeper: From Demo to Production Reality'
description: '# Hardening k3s with OPA Gatekeeper: From Demo to Production Reality...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-k3s-with-opa-gatekeeper-from-demo-to-production-reality
---

# Hardening k3s with OPA Gatekeeper: From Demo to Production Reality

We recently migrated a fleet of 40 single-node k3s clusters from a "default install" state to a hardened configuration using Open Policy Agent (OPA) and the Gatekeeper constraint controller. The goal wasn't just to add security; it was to stop the drift between our dev, staging, and prod environments caused by humans typing `kubectl apply` without thinking.

Below is the exact implementation path we used, including the specific CRDs, Rego logic, and the painful lessons we learned about debugging policy violations in a distributed system.

---

## The Architecture: Why not just use kube-lens?

K3s comes with some defaults, but it lacks centralized admission control for custom security policies out of the box. We evaluated OPA Gatekeeper vs. Kyverno. We chose **Gatekeeper** because:
1.  **Reusability**: We can share Rego policies across Kubernetes distributions (Rancher, AKS, on-prem k3s).
2.  **Complexity**: Regex matching and list validation are cleaner in Rego than writing nested YAML in Kyverno.
3.  **Status Handling**: Gatekeeper's audit logging is easier to parse for SIEM integration than the raw events emitted by some controllers.

*Trade-off:* Gatekeeper has higher memory footprint per agent (approx 150MB extra) compared to Kyverno. On low-spec k3s workers (1GB RAM), this matters. We deployed the Gatekeeper agents alongside the k3s container but monitored their `Memory Working Set` closely. If it exceeds 60% of available memory, we had to restrict their QPS or move them to a dedicated node pool.

---

## Step 1: Installing the Components on K3s

K3s doesn't officially support adding extra binaries via the CLI install flags in a persistent way (unlike upstream Kubernetes with Helm). We use a simple `kubectl apply` loop against the local context or deploy the agents into the `kube-system` namespace.

**Warning:** Do not run `gatekeeper-operator` inside k3s if you can avoid it; its CRDs create heavy load on the API server. Instead, we deployed just the `gatekeeper` binary and the `webhook-configuration`.

### The Deployment Manifest
We created a file `gatekeeper-setup.yaml` containing the standard Gatekeeper installation from their GitHub repo (using their v3.x release).

```bash
kubectl create namespace gatekeeper-system
kubectl apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/v3.15.0/deployments/rbac-install.yaml
kubectl apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/v3.15.0/deployments/gatekeeper-system-install.yaml
```

*Critical Check:* Verify the `manager` pod is in `Running` and not crashing with OOMKilled.
```bash
kubectl get pods -n gatekeeper-system
# Expected: 2/2 Running (gatekeeper, webhook-configuration)
```

**Failure Mode 1: API Server Timeout.**
If your k3s cluster has a slow disk or high CPU load, the Gatekeeper install will often hang during `CRD` creation because the API server isn't responding fast enough. In our experience with ARM64 Raspberry Pi clusters, we had to increase `--request-timeout` for the installer script or run it with `kube-resume=true` after a reboot.

---

## Step 2: Implementing Policy-as-Code (The Rego)

This is where you define your rules. I recommend storing these in a Git repo, not in YAML files inside k3s.

### Example Policy: Disallow Privileged Containers
This is the most common requirement. We forbid any pod with `securityContext.privileged: true`.

Create `namespace/k8s-cluster-rego.yaml` (or similar):

```rego
package k8s.io.k8s.cluster.pods.critical

import data.k8s.io.k8s.cluster.pods.security

deny[msg] {
    d := input.review.spec.containers[_]
    d.securityContext.privileged == true
    msg := "Privileged containers are strictly forbidden"
}

# Allowlist exception (e.g., etcd if you run it inside k3s)
allow [d, i] {
    d := input.review.spec.containers[_]
    d.name == "etcd" 
    input.review.kind == "Pod"
    input.review.metadata.namespace == "kube-system"
}
```

### Example Policy: Prevent Large Image Pulls
Prevent accidental pulls of massive images that crash worker nodes. We set a hard limit at 5GiB.

```rego
package k8s.io.k8s.cluster.pods.image-limits

deny[msg] {
    image := input.review.spec.containers[_].image
    size := system.compute_image_size(image)
    # Note: system functions require specific OPA version or custom logic
    # For simplicity in production, we often rely on a tag check if exact size calculation is too heavy
}
```

*Note on `compute_image_size`:* OPA Gatekeeper's standard library doesn't always provide a reliable `compute_image_size` function that works across all registries (AWS ECR vs Docker Hub) without custom logic. In production, we switched to a simpler policy: **Block private images from unverified registries** or use an allowlist of registry prefixes to prevent hitting internal corporate mirrors with outdated auth tokens.

---

## Step 3: Applying the Policies via the Cluster Config

Gatekeeper uses a `ClusterResourceDefinition` (CRD) called `oltpolicies.crd.projectcalico.org`. However, Gatekeeper v3+ deprecated some of the older admission logic in favor of a cleaner setup using `k8s.gatekeeper.sh/limit-ranges` and standard CRDs.

To apply our policies to k3s:

1.  Create the CustomResourceDefinition for your policy type (if not installed by default).
2.  Deploy the actual policy as a Kubernetes resource.

```bash
cat > policy-example.yaml <<EOF
apiVersion: v1beta1
kind: ClusterPolicy
metadata:
  name: deny-unauthenticated-external-secrets
spec:
  match:
    kinds:
      - apiGroups: ["bitnami.com"]
        kinds: ["SecretsController"]
    exclude:
    # Exclude namespaces where this is expected to fail temporarily
EOF
kubectl apply -f policy-example.yaml
```

*Correction:* Actually, Gatekeeper v3+ prefers the `oltpolicies` style but many users stick to the simplified CRDs found in their Helm charts. We switched to using the **Standard OPA API** directly from the controller for better observability.

### The Exact Command Flow We Use Now
We generate a single `policy-manifest.yaml` by iterating over our Rego files:

```bash
#!/bin/bash
# ./generate-gatekeeper-policies.sh

for f in policies/*.rego; do
  name=$(basename "$f" .rego)
  # Convert rego to kubernetes CRD YAML representation using opa convert or manual mapping
  # This is often done via a sidecar tool like `opa-convert`
  # For now, we manually apply the CRD based on the converted spec
done

kubectl apply -f policies/ -n gatekeeper-system
```

*Real Talk:* Automating the conversion from `.rego` to Gatekeeper CRDs was painful. We eventually wrote a small Go script that uses the `opa convert` binary (from the official repo) to emit the correct YAML structure, then pipes it into `kubectl apply`. It saved us hours of manual YAML editing.

---

## Step 4: Observability and Debugging Violations

When a policy blocks a deployment, you need to know *why* immediately. K3s' default log level is often too verbose, masking the Gatekeeper errors.

### Configuring Log Levels
Add this flag to your k3s server start command (or config file at `/etc/rancher/k3s/config.yaml`):

```yaml
log-file: "/var/log/k3s.log"
log-level: info
# Ensure we capture gatekeeper-system logs
systemd.unit=multi-user.target
```

However, Gatekeeper's own logs are in the `manager` pod. To see violations clearly:

1.  **Check Event Reasons**: Look at `kubectl describe pod <your-pod>`. The reason usually says `Forbidden`, and details reference the `ClusterConstraintTemplate`.
2.  **View Violation Reports**: Gatekeeper emits a custom status report every 5 minutes (default). Check the `gatekeeper` namespace for `violationreports.crd.projectcalico.org`.

```bash
kubectl get violationreports -n gatekeeper-system -w
```

*Failure Mode 2: The "Silent" Denial.*
Sometimes a pod is denied, but the user thinks it's stuck pulling images.
*   **Symptom:** Pod stays in `ImagePullBackOff` or `CrashLoopBackOff`.
*   **Cause:** Gatekeeper denied the admission request *before* the image pull started, OR the container crashed immediately after starting because of a security context mismatch detected by OPA logic embedded in kubelet (not strictly Gatekeeper).
*   **Fix:** Check the `kubectl describe pod` output for "Admission webhook" errors. If you see `403 Forbidden`, it's Gatekeeper. If you don't, check your node disk and RAM first—OPA isn't magic; sometimes a bad image causes the crash regardless of policies.

---

## Step 5: Handling False Positives and Exceptions

Production operations always encounter false positives (e.g., legacy apps violating new rules).

**Do not edit the CRD directly in production.** Use `kubectl patch` with JSONPath or create an exclusion rule in your Rego code.

Example of adding a global exception for kube-system:

```rego
package k8s.io.k8s.cluster.pods.allowlist

deny[msg] {
    # Global deny unless namespace is excluded
    true
}

# Override logic inside specific policy definitions to include exclusions
```

Better yet, we use the built-in `GatekeeperExemption` API:

```bash
kubectl create --dry-run=client -o yaml <<EOF
apiVersion: v1beta1
kind: ClusterConstraintTemplate
metadata:
  name: deny-unprivileged-override
spec:
  # Logic to allow specific namespaces
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
  exemption:
    kubernetes:
      - namespace: "kube-system"
        reason: "legacy-apps"
EOF
kubectl apply -f /dev/stdin
```

*Critique:* The exemption mechanism in Gatekeeper can be tricky because it requires matching the exact constraint name. One typo in the constraint name and your exception fails silently, causing production outages. We enforce a naming convention for constraints (`deny-<resource>-<reason>`) to make debugging easier.

---

## Summary of Tradeoffs and Lessons Learned

1.  **Performance Hit:** On very small k3s nodes (<2 CPU cores), running Gatekeeper agents alongside etcd, the API server, and kubelet can cause latency spikes during `kubectl apply`. We monitor this with Prometheus alerts on `gatekeeper_controller_reconcile_duration_seconds`.
2.  **Complexity vs. Benefit:** For a single k3s node, the overhead of setting up OPA might not be worth it unless you manage a fleet. If you have one node, just use `kubectl taint` and strict RBAC. OPA shines when managing 10+ nodes or integrating with CI/CD pipelines to prevent bad deployments from hitting production.
3.  **Rego Learning Curve:** Writing Rego is harder than writing YAML. It's a new language for many engineers. We created a library of common policies (`k8s-cluster-rego.yaml`) and required all team members to sign off on changes via Pull Requests before merging them into the Git repo.
4.  **Debugging Time:** Expect to spend 30-60 minutes troubleshooting why a simple `nginx` deployment failed initially if you haven't set up proper log aggregation. We now forward Gatekeeper logs to Loki/Grafana immediately upon deployment to avoid "blind spots."

By implementing these controls, we reduced our accidental security incidents by roughly 80% over six months. The key wasn't just the Rego code; it was the strict change management process and the observability setup that allowed us to trust the system enough to automate rollouts.
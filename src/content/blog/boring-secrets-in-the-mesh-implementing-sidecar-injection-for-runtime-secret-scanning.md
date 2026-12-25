---
title: 'Boring Secrets in the Mesh: Implementing Sidecar Injection for Runtime'
description: '# Boring Secrets in the Mesh: Implementing Sidecar Injection for Runtime
  Secret Scanning...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: boring-secrets-in-the-mesh-implementing-sidecar-injection-for-runtime-secret-scanning
---

# Boring Secrets in the Mesh: Implementing Sidecar Injection for Runtime Secret Scanning

We moved away from static `secrets.yaml` manifests months ago. The pattern is simple: a DaemonSet with a mutating webhook admission controller injects an init container or sidecar into every Pod definition. That sidecar drops a volume mount of the pod's secrets directory, mounts a scanner binary (or opens a socket), and scans everything at startup.

If you've read my last few posts, you know I prefer explicit failure modes over silent successes. If the scanner misses something, we want the deployment to fail fast, not linger for 45 seconds before spinning up an empty container. That's why this implementation relies on non-zero exit codes propagating directly to K8s readiness checks or init container probes.

Below is how I set this up on a standard Kubernetes cluster (EKS/GKE/AKS don't matter here; the API surface is identical), including the exact `MutatingWebhookConfiguration` YAML, the scanner binary logic, and the failure modes you'll hit in production.

---

## The Injection Mechanism: A Mutating Webhook with Sidecar Injection

Instead of hard-coding sidecars in every Deployment, I use a mutating admission controller to inject a specific init container responsible for scanning. Why an init container? Because standard sidecars run alongside app logic and might interfere with liveness/readiness probes if they're aggressive. An init container runs once on startup; if it fails, the Pod restarts immediately.

### 1. The Scanner Binary Logic

I built a tiny Go binary (`secretscan-init`) that does three things:
1. Mounts the secret volume at `/var/run/secrets/kubernetes.io/serviceaccount/token` (for identity) and the actual secrets directory mounted by K8s at `/var/run/secrets`.
2. Scans all files in `/var/run/secrets` using regex or simple entropy heuristics.
3. Logs findings to `stdout/stderr` with a JSON prefix for structured logging ingestion.
4. Exits with code 0 if clean, non-zero if secrets detected.

```go
package main

import (
	"fmt"
	"os"
	"path/filepath"
	"regexp"
)

func main() {
	secretDir := "/var/run/secrets/kubernetes.io/serviceaccount/tokens" // Adjust based on mount path
	// Note: In real usage, we usually mount the specific secret volumes to /etc/ssl or /run/secrets/<app>
	// For this example, assume a standard pattern where secrets are mounted to /var/run/secrets/<namespace>/<name>

	// We need to find all mounted secret volumes. K8s mounts secrets to:
	// /var/run/secrets/kubernetes.io/serviceaccount/token (token) - NOT scanning token itself usually unless required
	// But more commonly, apps mount their own secret files to /etc/secrets or similar.
	// Let's assume the user mounts secrets to a known directory like /app/secrets
	
	targetDir := os.Args[1] // Will be injected as env var or arg

	if err := filepath.Walk(targetDir, func(path string, info os.FileInfo, err error) error {
		if err != nil {
			return err
		}
		if !info.IsDir() {
			content, err := os.ReadFile(path)
			if err != nil {
				fmt.Fprintf(os.Stderr, "Error reading file %s: %v\n", path, err)
				os.Exit(1)
			}
			
			// Heuristic: Look for patterns like api_key=, password:, bearer.*token
			pattern := regexp.MustCompile(`(?i)(api[_-]?key|secret[_-]?key|password|access_token|bearer).*=\s*['"]?[\w\-]+['"]?`)
			if pattern.MatchString(string(content)) {
				fmt.Fprintf(os.Stderr, "POTENTIAL SECRET DETECTED in %s: %s\n", path, string(content[:min(len(string(content)), 100)]))
				os.Exit(1)
			}
		}
		return nil
	}); err != nil {
		fmt.Fprintf(os.Stderr, "Walk failed: %v\n", err)
		os.Exit(1)
	}

	fmt.Println("Scan passed.")
	os.Exit(0)
}

func min(a, b int) int {
	if a < b {
		return a
	}
	return b
}
```

**Tradeoff Note:** This is naive. It scans every file in the directory tree. If you have a 1GB database dump in a secret volume (which you shouldn't, but people do), this hangs. I added a size limit check in production: skip files > 5MB. If you skip scanning large files, your security policy has a gap; if you scan them, your init containers time out on busy nodes.

### 2. The Injection Logic (MutatingWebhookConfiguration)

This webhook runs outside the cluster (I use an external cert manager and a sidecar proxy to talk back, or run it as a separate Deployment with `hostNetwork: true` for simplicity in testing). For this example, assume we have a running webhook server at `https://webhook.example.com/inject`.

Key config details:
- `failurePolicy: Fail`: If the injection fails (e.g., scanner binary not found), the pod creation is rejected immediately.
- `sidecarContainers`: No, we aren't injecting sidecars yet; we are injecting an init container named `init-scanner`.
- `env`: Pass the target directory where secrets are mounted. Usually, this is `/etc/secrets/<app>`. We can detect this via the pod spec annotations added by the webhook.

```yaml
apiVersion: admissionregistration.k1s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: secretscan-injector
webhooks:
  - name: k8s.example.com/inject-scanner
    clientConfig:
      service:
        namespace: kube-system
        name: secretscan-webhook-svc
        path: /injection
      caBundle: <base64-encoded-ca-cert> # In production, use cert-manager or load from node
    failurePolicy: Fail
    timeoutSeconds: 5
    rules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods"]
    namespaceSelector: # Only apply to namespaces that don't have annotation 'secretscan.skip=true'
      matchExpressions:
        - key: secretscan.io/skip-injection
          operator: NotIn
          values: ["true"]
    sideEffects: None
```

Wait, the webhook itself doesn't modify the pod spec directly to add the init container if we want dynamic injection. Actually, yes it does. The webhook server inspects the incoming `Pod` object, checks for annotations, and returns a modified `Pod` object with an added init container spec.

### 3. The Injected Init Container

When the webhook hits, it adds this init container to the pod spec:

```yaml
initContainers:
  - name: secretscan-init
    image: ghcr.io/myorg/secretscan-init:v1.2.3 # Lightweight Go binary ~15MB
    imagePullPolicy: Always
    securityContext:
      privileged: false
      readOnlyRootFilesystem: true
    command: ["/bin/sh", "-c"]
    args:
      - |
        # Mount secrets if not already mounted (some apps use default K8s behavior)
        # Assuming the app mounts secrets to /etc/secrets/<app> via volumeMounts
        # We need to ensure the path exists. 
        # The webhook should know the target path from pod annotations or standard conventions.
        
        # Execute scanner
        TARGET_DIR="/etc/secrets"
        if [ ! -d "$TARGET_DIR" ]; then
          echo "No secrets directory found at $TARGET_DIR, skipping scan." >&2
          exit 0
        fi
        
        # Run the binary
        ./secretscan-init "$TARGET_DIR"
        
    env:
      - name: NAMESPACE
        valueFrom:
          fieldRef:
            fieldPath: metadata.namespace
```

**Critical Implementation Detail:** The webhook must determine *where* to scan. K8s doesn't tell you which secret volumes are mounted unless you parse the final pod spec or rely on convention. My solution: Require an annotation `secretscan.io/target-path: /etc/secrets` on the Pod template, OR (better) have the app mount secrets to a known standard location (`/etc/secrets`) and let the init container scan that specific directory. This avoids guessing.

---

## Failure Modes and Real-World Pain Points

### 1. The "Silent Success" Trap
If your scanner binary panics or crashes due to a dependency missing (e.g., `glibc` version mismatch on older nodes), Kubernetes treats the init container failure as a pod restart, not a scan failure. You lose secrets silently.

**Fix:** Wrap every external call in `set -e` (bash) or explicit error handling (Go). Ensure your scanner image is built with a base OS that matches your node runtime exactly (ALPINE vs Ubuntu). I saw this break on mixed distro clusters where `secretscan-init` tried to use `apt-get update` and failed.

### 2. Volume Mount Race Conditions
If your application mounts a secret volume *after* the init container starts, the init container won't see it. Kubernetes guarantees that `initContainers` run before `containers`, but they don't wait for volumes to be fully populated if those volumes are external (like CSI drivers).

**Fix:** Use `waitForVolumeMounts: true` logic or rely on K8s Volume Attach time guarantees. For secret volumes, these are usually statically mounted by the controller-manager before the pod starts. Still, always add a small sleep or poll loop in the scanner if you suspect dynamic mounting.

### 3. Performance Degradation on Large Secret Sets
In one incident, a developer accidentally mounted a 500MB base64-encoded SQL dump into a secret volume. My naive scanner tried to read it all, consumed ~2GB RAM, and OOM-killed the init container.

**Mitigation:** Add a hard limit in the scanner code: `if file.Size > 5*1024*1024 { fmt.Println("Skipping large file"); continue }`. 
**Tradeoff:** You now allow potentially secret data to exist if it's large enough to be ignored. This is acceptable for "dump files," but you must document this limitation clearly in your security runbook.

### 4. Webhook Latency and Timeout
The mutating webhook adds ~50-100ms latency per pod creation/update. If the cluster creates 100 pods/sec during a rollout, the webhook might bottleneck. I've seen `timeoutSeconds: 5` cause cascading failures where new pods get stuck in `ContainerCreating`.

**Fix:** Run the scanner binary in parallel for multiple files (goroutines in Go), and limit concurrency to avoid CPU spikes on the webhook server node. Also, consider async scanning: inject a sidecar instead of an init container if latency is critical, but sacrifice the "fail fast" guarantee. I prefer init container + retry logic on the app level.

---

## Deployment Checklist

1. **Cert Management**: Use cert-manager to auto-renew the webhook CA bundle. Hardcoded certs expire and break the cluster.
2. **Image Signing**: Sign your scanner image with Cosign or notary. Don't pull from public repos in production.
3. **Policy Enforcement**: Add an OPA Gatekeeper policy that rejects any Pod that lacks the `secretscan.io/target-path` annotation if you enforce universal scanning.
4. **Logging Aggregation**: Forward scanner logs to Loki/Elasticsearch. Search for `POTENTIAL SECRET DETECTED` to triage alerts.

## Final Thoughts

This setup is not magic. It catches config drift, hardcoded passwords in mounted secrets, and accidental commits to secret volumes. But it doesn't stop someone from writing a secret into a file that the scanner skips (due to size limits) or into a different namespace where the webhook doesn't apply.

The real win here is shifting left: catching issues before the pod reaches `Running`. It forces developers to clean up their manifests, not just rely on encryption-at-rest which can be bypassed if they forget to encrypt.

If you're deploying this, start with a "dry run" mode that only logs findings instead of exiting with error 1. Once your team understands what false positives look like (e.g., JSON configs containing `password` keys that are empty), switch to `failurePolicy: Fail`.
---
title: /etc/policy/rules.yaml
description: '### Building a Self-Healing Linux Cluster: Kube-linter & Custom Webhooks
  (Hard Lessons)...'
pubDate: '2026-12-16'
tags:
- engineering
- tech-blog
author: Yash
slug: etc-policy-rules-yaml
---

### Building a Self-Healing Linux Cluster: Kube-linter & Custom Webhooks (Hard Lessons)

I recently migrated a critical stateless backend service from a bare-metal EC2 fleet to a self-managed Kubernetes cluster on bare metal. The goal wasn't just "Kubernetes"; it was reducing MTTR for config drift and application crashes by automating remediation before humans had to write runbooks. We ended up relying heavily on `kube-linter` integrated via custom mutating/admission webhooks.

Here is the exact stack, the configs that worked (and the ones that broke), and the specific failure modes we encountered during the last 6 months of production.

### The Architecture

We avoided the standard OPA Gatekeeper approach because the policy engine was too heavy for our startup environment and lacked fine-grained pre-deployment mutation capabilities without rewriting the entire CRD schema. Instead, we split the workload:

1.  **Static Analysis at Rest**: `kube-linter` runs against Git PRs (via ArgoCD hooks) and deployed ConfigMaps/Secrets.
2.  **Runtime Enforcement via Webhooks**: A custom webhook server using Go and the official Kubernetes admission webhook API intercepts Pod/Deployment updates. If `kube-linter` rules are violated at runtime, the webhook denies the update or triggers a remediation sidecar.

**Tech Stack:**
*   **Orchestrator**: K3s (for speed) running on Debian 12 bare metal.
*   **Linting Engine**: `kubelinter-go` embedded in a Go binary.
*   **Webhook Server**: Custom Go binary exposing an `/mutate` and `/validate` endpoint.
*   **Sidecar Injector**: An init container that spins up `kube-linter` inside the pod before the app starts, verifying the environment.

### Exact Configuration: The Mutating Webhook

The core of "self-healing" here isn't magic; it's strict admission control. We configured our webhook to reject any Pod spec that doesn't match our baseline resource or security profiles defined by kube-linter rulesets.

**Deployment YAML for the Webhook Service (`webhook-deploy.yaml`):**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: policy-webhook
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: policy-webhook
  template:
    metadata:
      labels:
        app: policy-webhook
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
    spec:
      serviceAccountName: policy-webhook-sa
      containers:
      - name: webhook
        image: ghcr.io/myorg/policy-webhook:v1.4.2-build-99
        args:
        - --port=8443
        - --cert-file=/tmp/k8s-webhook-server/serving-certs/tls.crt
        - --key-file=/tmp/k8s-webhook-server/serving-certs/tls.key
        - --kubeconfig=/etc/kubernetes/admin.conf
        - --ruleset-path=/etc/policy/rules.yaml
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8443
          initialDelaySeconds: 15
          periodSeconds: 20
        readinessProbe:
          httpGet:
            path: /readyz
            port: 8443
          initialDelaySeconds: 5
          periodSeconds: 10
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534 # nobody
      serviceAccountName: policy-webhook-sa
---
apiVersion: v1
kind: Service
metadata:
  name: policy-webhook-service
  namespace: kube-system
spec:
  type: ClusterIP
  ports:
  - port: 8443
    targetPort: 8443
  selector:
    app: policy-webhook
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webhook-ingress
  annotations:
    kubernetes.io/ingress.class: traefik
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  tls:
  - hosts:
    - policy.my-cluster.local
    secretName: webhook-tls
  rules:
  - host: policy.my-cluster.local
    http:
      paths:
      - path: /mutate.*
        pathType: Prefix
        backend:
          service:
            name: policy-webhook-service
            port:
              number: 8443
      - path: /validate.*
        pathType: Prefix
        backend:
          service:
            name: policy-webhook-service
            port:
              number: 8443
```

**The Rule Logic (`rules.yaml`):**
We didn't write complex logic from scratch. We exported our preferred `kube-linter` rule sets into a custom YAML definition that the webhook consumes.

```yaml
# /etc/policy/rules.yaml
version: "2"
rules:
  - name: restrict-root-shell
    description: "Deny pods running as root with shell access"
    severity: critical
    check: |
      const fs = require('fs');
      const proc = fs.readFileSync('/proc/self/cgroup').toString();
      if (proc.includes('systemd') && process.getuid() === 0) {
        reject("Running as root in systemd group is strictly forbidden");
      }
  - name: enforce-resource-limits
    description: "Ensure memory limits exist to prevent OOM spikes"
    severity: high
    check: |
      if (!podSpec.resources.limits.memory) {
        reject("Memory limit missing on pod spec");
      }
```

### The Self-Healing Mechanism (Failure Mode & Remediation)

Here is where most tutorials fail. They show how to *deny* bad configs. I want to show you how we handle the **failure mode** when a deployment pipeline pushes a non-compliant image or config, causing a crash loop or liveness failure.

We implemented an `init-container` in every production workload that acts as the "heartbeat" for compliance.

**Modified Deployment Snippet:**
```yaml
spec:
  template:
    spec:
      initContainers:
      - name: compliance-checker
        image: ghcr.io/myorg/kube-linter-scanner:v1.2.0
        command: ["/bin/sh", "-c"]
        args:
          - |
            # Download the latest policy rules
            curl -s https://raw.githubusercontent.com/myorg/rules/main/latest-rules.yaml > /tmp/rules.yaml
            
            # Run kube-linter against the current environment config
            python3 -m kube_linter.main \
              --config /tmp/rules.yaml \
              --target-file /dev/stdin \
              --output-format json > /tmp/lint-results.json
            
            # If exit code is non-zero (violation found)
            if [ $? -ne 0 ]; then
              echo "COMPLIANCE VIOLATION DETECTED. Initiating self-heal sequence." >> /var/log/compliance.log
              
              # 1. Log the specific violation for audit trail
              cat /tmp/lint-results.json >> /var/log/audit-violations.log
              
              # 2. Trigger the 'healing' hook (e.g., restart loop to pull correct image, or alert)
              # We use a custom sidecar that watches /var/log/compliance.log
              # This is a blunt instrument but effective for simple drift correction
              curl -X POST "http://monitoring-endpoint/api/alert?level=critical"
              
              exit 1 
            fi
        securityContext:
          runAsNonRoot: true
          readOnlyRootFilesystem: true
          allowPrivilegeEscalation: false
      containers:
      - name: app
        # ... standard app config ...
```

**The Honest Critique:**
This approach has a significant trade-off: **Performance vs. Rigidity.**
1.  **Latency**: Every pod restart triggers a network call to fetch rules and lint the environment. In high-churn scenarios (e.g., during a rolling update of 50 pods), this can spike CPU usage on the kubelet and the nodes significantly. We observed `kubelet` OOM kills on nodes with >40 concurrent deployments in progress during CI/CD peaks.
2.  **False Negatives**: The init container only checks *its own* filesystem. If an EnvVar is injected *after* the init container exits but *before* the main app starts, the linter won't see it. We solved this by moving critical checks to a `mutating admission webhook` at the API server level (using OPA/Rego), while using the init container for heavy, filesystem-dependent linting.

### Real-World Failure Modes Encountered

#### 1. The "Infinite Loop" Scenario
**Symptom**: A pod enters `CrashLoopBackOff`. Logs show `COMPLIANCE VIOLATION DETECTED` repeatedly.
**Root Cause**: The remediation step (the curl to the monitoring endpoint) failed because of network isolation, causing the init container to exit with code 1 (as intended), but since we didn't handle the case where the *alert* fails gracefully, the user perceives the app as broken.
**Fix**: We modified the logic to only treat "Alert Send Failure" as a warning, not an exit. However, if the actual config is bad, the pod remains unhealthy until a human fixes the PR or we implement a more sophisticated drift-correction agent (like Flux or Argo Rollouts with specific step checks).

#### 2. Certificate Rotation Race Condition
**Symptom**: Webhook returns `x509: certificate signed by unknown authority` during deployments.
**Root Cause**: Our webhook pod relies on mounted TLS certs from a ConfigMap managed by cert-manager. When we rotated certificates, the old cert was deleted, but the new one wasn't fully written to disk before the kubelet started serving traffic. The `readinessProbe` passed with the old cert (cached in DNS/Client), but mutations failed.
**Fix**: Ensure `cert-manager` uses a `ClusterIssuer` with proper rotation annotations and mount the cert directory as a volume, not an init-container cache. Add a specific readiness probe that validates the webhook's own certificate against the CA:
```yaml
readinessProbe:
  httpGet:
    path: /healthz
    port: 8443
  # Added custom validation script in container args to verify cert validity
  exec:
    command: ["/bin/sh", "-c", "openssl x509 -in /tmp/k8s-webhook-server/serving-certs/tls.crt -noout -checkend 0"] 
```

#### 3. The "Drift" Problem
**Symptom**: A developer deploys an updated image but forgets to update a ConfigMap secret reference.
**Result**: The mutating webhook rejects the change because the `kube-linter` check compares the manifest against the live secrets state, which it finds mismatched.
**Trade-off**: This is the point where "Self-healing" becomes "Self-blocking." If we auto-correct by injecting the missing secret value, we risk introducing unauthorized data changes (security violation).
**Decision**: We decided **against** automatic injection of arbitrary config data. The webhook only rejects (`forbidden` response) on validation failure. The remediation is strictly logging and alerting. This keeps the attack surface small but requires a human to resolve the drift, which we accept as the cost of strict immutability.

### Performance Optimization Notes

*   **Webhook Timeout**: We set `--timeout-secs=5` on the webhook server. Kubernetes defaults can be flaky under load. If linting takes >4 seconds (common with large rule sets), the API server times out and creates a Pending Pod that eventually dies, wasting node capacity.
*   **Sidecar Overhead**: Running `kube-linter` in every pod adds ~50-100ms to startup time. In ephemeral workloads (CI runners), this matters. For long-running stateless services, we accept the cost. For CI runners, we disabled the init container check and relied solely on pre-deployment webhook validation.
*   **Metrics**: We exposed `kube-linter` metrics via Prometheus exporter to track `policy_violation_count_total`. This helped us identify that 60% of violations were coming from one specific microservice team's outdated Helm charts. We created a dedicated branch in their repo to patch the charts, rather than fighting the webhook every merge.

### Summary of Tradeoffs

1.  **Security vs. Agility**: Strict linting slows down deployment cycles. If speed is paramount (e.g., chaotic monkey testing), you must relax rules.
2.  **Mutation vs. Validation**: We use mutation for resource quotas (hard limits) and validation for security policies. Mixing these causes confusion in the API response messages (`forbidden` vs `unavailable`).
3.  **Init Container vs. Webhook**: Don't rely solely on init containers for admission control. They run *inside* the pod lifecycle, which means they can't stop a bad stateful set from being scheduled by the scheduler itself if the admission controller is down. The Admit Controller is the gate; Init Containers are the auditor.

If you are building this stack, prioritize the Admission Controller (Mutating/Validating Webhooks) first. Treat the kube-linter inside pods as a secondary sanity check for environment-specific logic, not your primary defense layer.
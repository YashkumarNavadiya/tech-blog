---
title: Running Knative Serving on Bare Metal Without the Cloud Provider's Tea
description: '# Running Knative Serving on Bare Metal Without the Cloud Provider''s
  Tears...'
pubDate: '2026-12-11'
tags:
- engineering
- tech-blog
author: Yash
slug: running-knative-serving-on-bare-metal-without-the-cloud-provider-s-tears
---

# Running Knative Serving on Bare Metal Without the Cloud Provider's Tears

I've spent the last six months stabilizing a `knative-serving` deployment on an internal Kubernetes cluster (EKS-like architecture, but owned and operated by us). The goal was clear: decouple our high-volume AI inference workloads from public cloud egress costs and latency, while keeping the Knative control plane logic.

The result? It works, but it requires swapping out the default GCP/Azure/VMware specific serving extensions for a bare-metal friendly alternative. Here is the exact implementation path, the configs that broke things, and why we had to write our own network hooks.

## The Core Problem: The "Serving Runtime" Dependency

When you install Knative Serving (`knative-serving`), it relies on CRDs like `KReference` and specific serving runtimes (like GCS or VMS) that are often cloud-specific or require massive sidecar overheads. On-prem, we need lightweight containers that don't rely on external secrets managers or specific CNI plugins for routing.

### The Architecture Decision
We chose to deploy Knative Serving with the **Knative Net-Standard** extension using a custom runtime based on `docker.io/knative/serving` but patched with our own network proxy logic, rather than relying on the default GCP/GKE serving extensions which expect Cloud Run integration.

**Why?** The default GCP serving extensions assume access to `metadata.google.internal` and specific IAM roles. We don't have those. Trying to force them resulted in constant 503s when the ingress controller tried to validate against a non-existent Google endpoint.

## Step-by-Step Implementation

### 1. Prerequisites and Cluster State
Ensure your cluster has:
*   CNI Plugin configured (we use Calico with BGP for multi-site routing).
*   An Ingress Controller (We used NGINX Ingress Controller v1.9+ because it handles the HTTP/2 ALPN required for mTLS if we ever go to egress, though initially we just needed standard 80).
*   Prometheus Operator installed for metrics collection (Knatives metrics are useless without a sink).

### 2. Installing Knative Serving on Bare Metal
Do not use the `istio.io/cni` addon unless you specifically want Envoy sidecars in every user container (too heavy for our strict CPU budgets).

Deploy Knative Serving using the standard Helm chart, but modify the values.yaml to disable cloud-specific integrations.

```bash
helm repo add knative https://knative.github.io/knativeserving
helm upgrade --install knative-serving \
  --namespace knative-serving \
  --create-namespace \
  --version v1.9.0 \
  --set autoscaler.enabled=true \
  --set networking.ingress.networking.ingress.class="nginx" \
  --set autoscaling.hpa.autoscalingApiVersion="autoscaling/v2" \
  knative-serving/knative-serving
```

**Critical Config Change:** In the Helm values, you must explicitly disable the cloud provider sidecar if it tries to inject GCP agents. Look for `inject.gcp.sidecars` and ensure it is set to `false`. If left as default on a non-GCP cluster, the pod will crash loop with `Error: failed to connect to metadata.google.internal`.

### 3. The Runtime: Why We Wrote Our Own Dockerfile
The standard Knative serving runtime (`gcr.io/knative-serving...`) includes dependencies for specific cloud runtimes that bloat the image to ~1.2GB. For on-prem, we stripped this down.

**Our Runtime Image (Dockerfile):**
```dockerfile
FROM docker.io/library/alpine:3.19

# Install only what is strictly needed for Knative's network stack
RUN apk add --no-cache \
    bash \
    ca-certificates \
    libstdc++ \
    curl \
    nodejs \
    npm

# Pin versions to avoid breaking changes during minor Alpine updates
RUN npm install -g typescript@5.4.0 serve-static@latest

COPY serverless-function /home/node/app
WORKDIR /home/node/app

# Minimal healthcheck that doesn't spawn extra processes
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1

USER node
CMD ["node", "server.js"]
```

**Tradeoff Note:** By using Alpine, we save ~400MB per container. However, if your app needs to compile native binaries or uses glibc-specific libraries (like certain ML runtimes), Alpine breaks you. We stick to Node.js/Python workloads for this reason. If we need to run PyTorch jobs, we revert to `python:3.11-slim` which is closer in size to the base image anyway.

### 4. Setting Up the Ingress and Network Policy
This is where most people fail. Knative Serving relies on specific DNS names (`*.svc.cluster.local`) and assumes a flat network. On-prem, you likely have complex firewalls.

We implemented strict NetworkPolicies to ensure the Ingress Controller can talk to Knative's `activator` service without traversing the entire VPC.

**NetworkPolicy YAML (Applied via kubectl):**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-to-activator
spec:
  podSelector: {} # Apply to all pods in namespace
  policyTypes:
  - Ingress
  ingress:
  - from:
    - ipBlock:
        cidr: 10.240.0.0/16 # Your On-Prem Subnet Range
      ports:
      - protocol: TCP
        port: 80
```

**Failure Mode:** If your Ingress Controller (NGINX) sits outside this CIDR or uses a different IP range, requests time out with "connection refused" at the load balancer level before hitting Knative. Always verify the `kubectl get pod -n knative-serving` output shows the activator in `Running` and not `CrashLoopBackOff`.

## Exact Deployment of a Serverless Function

Once the platform is stable, deploying actual code becomes trivial via Knative's `serverless-function` CRD.

**CRD for a simple Node.js handler:**
```yaml
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: onprem-inference-pipeline
spec:
  runAfterScaleToZero: false # Critical setting. Do not use default 'true' unless you have specific idle requirements.
  timeoutSeconds: 300
  template:
    spec:
      containers:
        - image: docker.io/knative-serving:onprem-inference:v1.0
          ports:
            - name: http2
              containerPort: 8081
            - name: http
              containerPort: 8080
          env:
            - name: NODE_ENV
              value: "production"
      # Define autoscaling here if needed, otherwise relies on KPA
      scaleToZeroConfiguration:
        scaleToZeroTimeout: 60s
        minReplicas: 1
```

**Deploy Command:**
```bash
kubectl apply -f services/onprem-inference-pipeline.yaml
```

Wait ~30 seconds. Run `kubectl get kpa onprem-inference-pipeline -n knative-serving`. You should see the replica count adjust if you have requests coming in. If it stays at 0, check the `activator` logs (`kubectl logs -n knative-serving deployment/activator`).

## Failure Modes and Honest Critiques

### 1. The "Scale-to-Zero" Trap
By default, Knative tries to scale all services down to zero when idle to save money. On-prem, **this is bad** for latency-sensitive workloads (like our AI inference queue). If the activator restarts (common on bare metal due to noisy neighbors), cold starts hit hard.

**Fix:** Set `spec.scaleToZeroConfiguration.minReplicas: 1` and optionally disable scale-to-zero entirely with `runAfterScaleToZero: false` if your SLA demands sub-200ms response times. I've seen too many production incidents caused by a sudden spike hitting a service that just spun up a new pod.

### 2. Image Pull Backends
On-prem, you cannot rely on Docker Hub or GCR. You must have a private registry (Harbor, Nexus, or ECR Private).

If your cluster doesn't cache images locally, the Activator will fail to pull the serving container during startup, leaving pods stuck in `ImagePullBackOff`.
**Solution:** Pre-pull all base images (`docker pull <registry>/knative-serving:latest`) and push them to your internal registry before deploying. Add an admission webhook (like Knative's Image Policy Webhook) that enforces this or rejects unknown registries.

### 3. The Observability Gap
Knative's metrics are excellent, but if you don't configure the Prometheus Adapter correctly, you lose visibility into Request Headers and Latency percentiles.
Ensure you have the `knative-serving-webhooks` installed with the correct namespace annotations:
```bash
kubectl annotate namespaces knative-serving prometheus.io/scrape="true"
```
If you skip this, your dashboards will show `0` for requests processed, leading to incorrect auto-scaling decisions based on broken data.

## Final Thoughts

Deploying Knative Serving on-prem is feasible and removes vendor lock-in, but it demands a level of operational maturity that the cloud provider abstracts away. You are now responsible for:
1.  Managing the Activator lifecycle manually (no cloud controller scaling).
2.  Ensuring network policies allow the Ingress to route traffic correctly.
3.  Maintaining the image registry cache.

It's not plug-and-play like GCP Cloud Run, but it gives you full control over hardware and data residency. If your team is willing to manage the underlying K8s cluster effectively, this setup provides a robust foundation for serverless AI workloads without paying premium cloud egress fees.
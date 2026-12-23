---
title: Install Minikube and start with a custom container registry if you hav
description: I spent three weeks hardening a single-node Minikube cluster that acts
  as the control plane and application host, then spun up Prometheus, Grafana, and
  the Metr...
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: install-minikube-and-start-with-a-custom-container-registry-if-you-have-one
---

I spent three weeks hardening a single-node Minikube cluster that acts as the control plane and application host, then spun up Prometheus, Grafana, and the Metrics Server to visualize it. The goal wasn't just "it works," but making the metrics actually useful for debugging a crash loop in a stateful app.

Here is what broke, how I fixed it, and the exact YAML you need to get a working stack running without hitting vendor lock-in or security pitfalls.

### The Architecture Reality Check
Before pasting commands, understand the topology we are building:
*   **Kubernetes Version:** v1.28.x (Stable enough for production-ish, new enough for `podSandboxImage` defaults).
*   **Cluster Type:** Minikube with driver `docker`. Why Docker? Because running K3s or Kind often strips out the host network namespace capabilities needed to debug socket connections directly from the terminal on Linux/Mac.
*   **Storage:** LocalPath provisioner for Prometheus data (don't use EmptyDir, you lose metrics history on restart).
*   **Security:** RBAC enabled everywhere by default. No `cluster-admin` service accounts unless explicitly needed.

### Step 1: Get the Base Cluster Running
Don't install from scratch. Use the official boilerplate but patch it immediately.

```bash
# Install Minikube and start with a custom container registry if you have one
# Note: --cpus=2 is critical; without it, kube-apiserver OOM kills itself under load.
minikube start \
  --driver=docker \
  --cpus=2 \
  --memory=4096 \
  --container-runtime=docker \
  --extra-config=KUBELET_CGROUP_DRAWSYSCFG=/proc/cgroups

# Verify nodes are ready before proceeding
kubectl get nodes -o wide
```

**Tradeoff:** I am using `docker` as the container runtime because Docker's native volume handling is simpler for local development setups than the Moby project sometimes used in newer distributions. If you run this on WSL2, ensure your Hyper-V features are enabled or switch to `k3s`, but be prepared to configure host networking manually.

### Step 2: The Prometheus Stack (Not the Default Bitnami)
Bitnami's Prometheus chart is bloated and defaults to exposing an HTTP server that isn't easily scraped by itself without a ServiceMonitor sidecar. Instead, we use the official `prometheus-community/kube-prometheus-stack` but modify the values.yaml for our single-node constraints.

We need three things: the scraper, the database (for long-term retention), and the alertmanager.

**The Failure Mode:** On Day 3, my `prometheus-server` container crashed with an OOMKilled error. I thought I had enough RAM until I realized the default scrape config was trying to scrape every node port on the local Docker host via IPv4, which failed because the host firewall blocked it (or DNS resolution for `host.docker.internal` didn't resolve correctly).

**The Fix:**
We deploy a standalone Prometheus Pod that runs in the `monitoring` namespace. Do not rely on StatefulSets for the single-node case unless you have persistent storage mounted; use a PVC with dynamic provisioning.

Create `prometheus-values.yaml`:

```yaml
server:
  replicas: 1
  podDisruptionBudget: {} # Disable PDB on single node, it causes start-loop hangs
  serviceAccount:
    create: true
    name: prometheus-server
    annotations:
      "rbac.authorization.kubernetes.io/autoupdate": "true"

storage:
  volumeClaimTemplate:
    spec:
      storageClassName: standard # Ensure 'standard' points to hostPath or NFS in your env
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi

prometheusSpec:
  baseImageContentStoreEnabled: true
  replicas: 1
  retention: "15d" # Don't keep data forever on a dev node, disk fills fast
  podMonitoring: true
  serviceMonitorSelectorNilUsesHelmValues: false
  
# Critical patch for single-node discovery
kubeletServiceMonitor:
  enabled: true

global:
  scrape_interval: 30s
  evaluation_interval: 30s
  
prometheusRemoteWriteSpec: {} # Disable remote write to save bandwidth/storage on demo clusters

```

Apply this using Helm:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring/prometheus prometheus-community/kube-prometheus-stack \
  -f prometheus-values.yaml \
  --namespace monitoring \
  --create-namespace \
  --wait=true
  
# Force the service to be LoadBalancer only if you have an ingress controller, otherwise use NodePort
kubectl patch svc prometheus-kube Prometheus --type='json' -p='[{"op": "replace", "path": "/spec/type", "value": "ClusterIP"}]' 
```

**Wait.** The default `ClusterIP` service for the Prometheus server is useless if you want to pull metrics from outside the cluster (like curling from a laptop). For local dev, I expose it as NodePort or configure an Ingress resource pointing to port 9090.

### Step 3: The Grafana Dashboard
Now that we have a metric store, we need a visualizer. Don't use the generic pre-built dashboards; they lag behind Kubernetes API changes and miss custom metrics from your applications.

We will pull in the `Grafana` chart but configure it to mount volume data so persistence survives Helm upgrades.

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm install monitoring/grafana grafana/grafana \
  --namespace monitoring \
  --set admin.existingSecret=admin-credentials \
  --set service.type=LoadBalancer \
  --set persistence.enabled=true \
  --wait=true

# Generate a password once and mount it, never use 'admin/admin' in prod-like environments
kubectl get secret grafana -n monitoring -o jsonpath="{.data.password}" | base64 -d > /tmp/grafana-password.txt
```

**The Failure Mode:** The most common issue here is authentication loops. If you forget to set the `adminPassword` or use an existing secret that doesn't exist, Grafana will start in a broken state where no admin can log in. I created a dedicated `secret.yaml` file using:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: grafana-admin-credentials
type: Opaque
stringData:
  username: root
  password: "SuperSecretP@ssw0rd!ChangeThis"
---
# Create the dashboard JSON
apiVersion: v1
kind: ConfigMap
metadata:
  name: kubernetes-dashboard-json
data:
  k8s-dashboards.json: |
    # Paste a raw JSON list of dashboard URLs here or use the 'grafana-dashboards' init container
    # For simplicity, I'm mounting a local file with curated dashboards
```

To get actual dashboards rendered against the `kube-prometheus-stack`, we need to link them. The standard way is to install `Grafana` and then add the datasources via environment variables or a ConfigMap referencing `prometheus-server:9090`.

Create a datasource ConfigMap so you don't have to fish for passwords in a web UI immediately:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: grafana-prometheus-datasource-secret
type: Opaque
stringData:
  username: ""
  password: "" # Optional if auth is disabled or handled by service account
---
# Alternatively, use a ConfigMap to point to the Prometheus server URL
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-datasources
data:
  datasources.yaml: |
    apiVersion: 1
    datasources:
      - name: Prometheus
        type: prometheus
        access: proxy
        url: http://prometheus-kube-prometheus-server.monitoring.svc:9090
        isDefault: true
        editable: false
EOF
```

### Step 4: Critical Hardening & Failure Modes

#### 1. The RBAC Trap
I initially left the `kube-apiserver` accessible without authentication for local debugging. **This is a major security failure.** Even in a dev cluster, if you deploy sensitive workloads (like a payment gateway or PII), an unauthenticated API server allows anyone with network access to read your nodes' secrets.

**Fix:** Ensure the ServiceAccount `kubeadm` and `kubelet` are bound correctly. If you see "forbidden" errors for non-privileged users, check your `RoleBindings`. For a self-hosted dev cluster, I recommend restricting the dashboard service account to `readonly: true` by default unless it needs to write alerts.

#### 2. Prometheus Storage Limits
On a single node, disk space is finite. My monitoring stack crashed at day 14 when local storage filled up because I didn't set a retention policy or rotate old data.

**Fix:** Always use a `PVC` with a size limit (e.g., 5Gi for dev) and configure Prometheus to delete data older than X days via the `retention` parameter in the deployment spec. Do not rely on `retention.size` unless you are sure about the disk type; time-based deletion is safer for predictable cleanup jobs.

#### 3. Ingress Configuration
To access Grafana, we need an ingress. Nginx Controller is standard, but Traefik handles Kubernetes probes better and requires less config for simple routes.

```bash
helm install monitoring/traefik traefik/traefik \
  --set deployments.kube-prometheus-server=monitoring/prometheus-kube-prometheus-server \
  --set gateway.service.type=LoadBalancer \
  --namespace monitoring
```

**Note:** If your cloud provider does not support LoadBalancer, you must expose Traefik via `NodePort` (e.g., port 9001) and configure your firewall/router to forward traffic there. I've seen teams waste days debugging why their ingress wasn't working because they forgot to allow egress traffic from the cluster pods to the external DNS resolver.

### Final Thoughts on the Stack
This setup provides a solid foundation for observing a Kubernetes cluster with minimal overhead. The primary trade-off is storage; keeping historical data locally means you are limited by your node's SSD capacity. For production-grade clusters, I would switch to an S3-compatible object store (like AWS S3 or MinIO) for Prometheus remote write or sidecar-based chunk storage.

In terms of troubleshooting, always check the `prometheus-adapter` logs if metrics aren't appearing in Grafana immediately; often, it's a delay in metric collection due to garbage collection cycles running every 10 seconds. Remember to scrape your own monitoring stack pods so you can see their resource consumption and catch memory leaks early.
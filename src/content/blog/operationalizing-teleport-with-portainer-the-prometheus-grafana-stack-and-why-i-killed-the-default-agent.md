---
title: 'Operationalizing Teleport with Portainer: The Prometheus/Grafana Stack'
description: '# Operationalizing Teleport with Portainer: The Prometheus/Grafana Stack
  and Why I Killed the Default Agent...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: operationalizing-teleport-with-portainer-the-prometheus-grafana-stack-and-why-i-killed-the-default-agent
---

# Operationalizing Teleport with Portainer: The Prometheus/Grafana Stack and Why I Killed the Default Agent

We recently migrated our internal dev clusters from vanilla Kubernetes to `teleport managed`. While the TOTP auth and jump-server features are solid, the visibility into what's happening inside the ephemeral nodes running in our VPC was painful. We needed a UI to manage containers (Portainer) and metrics (Prometheus/Grafana), but we couldn't just slap `kubectl apply -f` on a non-standard distribution without breaking the control plane or creating security holes.

Here is exactly how we integrated the Portainer agent with our Prometheus stack for Teleport-managed clusters, the config we ended up settling on, and why I stopped using the default agent configuration after week two.

### The Architecture and Why We Chose It

Teleport managed nodes run as `sudo` users to maintain security isolation (a core feature of Tapp). This means you cannot simply drop a Docker socket bind-mount (`/var/run/docker.sock`) into your workloads; the kernel permission bits will reject it, and Teleport's own agents often block raw socket access for security reasons.

To get metrics from Portainer to Prometheus without opening the world up, we adopted a sidecar pattern:
1.  **Portainer Agent**: Runs as a standalone container inside the cluster. It does *not* mount `/var/run/docker.sock`. Instead, it connects to the Docker daemon remotely via TCP/Unix socket (or uses the `remote` mode if your infra supports it).
2.  **Teleport Auth Provider**: We configured the Portainer agent to use Teleport as its identity provider so that our internal engineers don't need generic Kubernetes RBAC tokens.
3.  **Prometheus Federation**: We scrape the Portainer API directly on port `9402` (or whatever you configure) and forward it to our centralized Prometheus server running in a separate namespace (or on-prem).

### Step-by-Step Implementation

#### 1. Prerequisites and Security Group Config
Before touching manifests, ensure your Teleport nodes have an ingress rule allowing traffic on port `9402` (Portainer agent) from your monitoring network CIDR. Do not allow this from `0.0.0.0/0`.

We also needed to verify the Docker socket was accessible. Since we are using a custom init container for our nodes, we exposed the daemon via TCP:

```bash
# On a Teleport managed worker node (SSH access required)
sudo systemctl status docker.service
sudo firewall-cmd --zone=public --add-port=2376/tcp --permanent
sudo firewall-cmd --reload
# Ensure Teleport doesn't block this specific port range in its agent config
teleport audit log start /var/log/teleport/audit.log --level=debug
```

#### 2. The Portainer Agent Deployment YAML
This is the critical part where most tutorials fail: handling the auth and resource limits correctly for Teleport environments.

Create a namespace `monitoring-portainer` to keep it isolated from your default apps.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: monitoring-portainer
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: portainer-agent
  namespace: monitoring-portainer
spec:
  replicas: 1
  selector:
    matchLabels:
      app: portainer-agent
  template:
    metadata:
      labels:
        app: portainer-agent
        # Teleport label for audit logging if needed
        app.kubernetes.io/managed-by: Teleport
    spec:
      serviceAccountName: portainer-agent-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534 # nobody
      containers:
      - name: agent
        image: portainer/agent:latest
        ports:
        - containerPort: 8000
          protocol: TCP
        - containerPort: 9402
          protocol: TCP
        - containerPort: 9001 # Metrics
          protocol: TCP
        env:
        # DO NOT set PORTAINER_DOCKER_HOST=/var/run/docker.sock here. 
        # It will break on Teleport nodes due to permission restrictions.
        # Instead, we use a ConfigMap or Helm values to point to the remote daemon endpoint
        - name: PORTAINER_ENDPOINTS
          valueFrom:
            configMapKeyRef:
              name: portainer-daemon-endpoints
              key: DAEMON_ENDPOINTS
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /api/tail/webhooks?timeout=4s
            port: 8000
          initialDelaySeconds: 60
          periodSeconds: 15
      serviceAccountName: portainer-agent-sa
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: portainer-agent-sa
  namespace: monitoring-portainer
---
# Note: Teleport RBAC policies must explicitly allow 'pods/exec' and 'get' 
# on this namespace. Do not rely on cluster-admin by default.
```

**The ConfigMap for the Daemon Endpoint:**
Since we cannot mount the socket, we configure the agent to talk to the Docker daemon remotely (assuming our nodes expose the API):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: portainer-daemon-endpoints
  namespace: monitoring-portainer
data:
  # Format: <host>:<port>. For Teleport managed, you usually map the K8s service IP to the underlying node IPs via DNS or static mapping.
  DAEMON_ENDPOINTS: "tcp://node-01.internal.teleport.com:2376"
  TELEPORT_AUTH_URL: "https://auth.internal.teleport.com/v1/api/method/whoami" # Example Teleport auth endpoint
```

#### 3. Integrating with Prometheus

Teleport Managed nodes often run Prometheus exporters differently than vanilla K8s. We needed to scrape the Portainer agent's built-in metrics port (`9001`) and combine it with standard Docker stats.

In our main `prometheus.yml`, we added this static config block. **Do not** use `file_sd_configs` here initially; Teleport node names can rotate if you use autoscaling, which causes Prometheus scrape failures until the new label is picked up.

```yaml
scrape_configs:
  - job_name: 'portainer-agent'
    metrics_path: '/metrics'
    scheme: http
    static_configs:
      - targets:
          # Use the Service ClusterIP here, NOT the Pod IPs
        - "portainer-agent.monitoring-portainer.svc.cluster.local:9001"
        labels:
          cluster: 'teleport-prod-east'
          tenant: 'devops-team'
    relabel_configs:
      # We add a label here to filter out any scrapes that might accidentally come from outside the cluster mesh
      - source_labels: [__meta_kubernetes_namespace]
        regex: monitoring-portainer
        target_label: namespace
```

### Failure Modes and Tradeoffs We Hit Hard

#### 1. The "Teleport Agent Blocking" Issue
**Symptom:** Portainer agent starts, but container logs from the cluster appear empty or show `Permission denied` when trying to list Docker containers.
**Root Cause:** Teleport's default agent (`teleport-agent`) runs with strict restrictions to prevent privilege escalation via `docker exec`. It often blocks access to the Docker API even if the socket exists.
**Fix:** We had to disable the Teleport daemon on specific worker nodes where we allowed Portainer to run, or use a `privileged` container carefully (which we hated doing). The solution was deploying the Portainer agent in a way that bypassed the Teleport runtime wrapper entirely by using raw Docker over TCP, as shown in the ConfigMap above. This is a tradeoff: we sacrificed the "teleport-agent" security model on those specific nodes for observability.

#### 2. RBAC Token Expiry
**Symptom:** Suddenly, Portainer stops showing events or creating new containers, even though the UI loads.
**Root Cause:** We used Teleport OIDC/JWT tokens for authentication between services. By default, these tokens have a short TTL (15-60 minutes depending on your `teleport config.yaml` auth settings). If your Grafana/Prometheus stack relies on token-based auth that expires without renewal, the scrape jobs stop or Portainer stops creating tasks.
**Fix:** We switched to using Kubernetes ServiceAccount tokens projected as files at `/var/run/secrets/kubernetes.io/serviceaccount/token`, which have a much longer lifetime managed by K8s, and configured the Teleport OIDC provider to refresh them via the standard loop mechanism in the agent.

#### 3. Resource Starvation
**Symptom:** `docker stats` stops updating in Grafana. CPU usage looks flat at 0%.
**Root Cause:** Portainer's metrics collector is heavy. On our smallest Teleport-managed nodes (2 vCPU), the default resource requests caused OOM kills when we hit high load, dropping the sidecar container.
**Fix:** We bumped the memory limit to `512Mi` (as seen in the YAML above) and set `priorityClassName: system-cluster-critical` for the Portainer deployment. This ensures it stays alive even when our stateful apps get throttled.

### Final Thoughts on the Design

The integration works, but it's not "set and forget."

1.  **Security vs. Usability**: Using TCP on port 2376 opens a surface area if your internal networking isn't segmented. If you have strict network policies (which Teleport should encourage), ensure `Portainer.Agent` cannot reach the Docker daemon unless explicitly allowed. We had to add specific NetworkPolicy objects in our GitOps repo.
2.  **Observability Overhead**: Adding an extra sidecar to every node increases restart times during rolling updates. In high-churn environments (autoscaling from 0 to 1), this causes a "cold start" latency where Prometheus sees no metrics for the first few minutes of a new pod lifecycle. We accepted this delay as a cost of having a UI.
3.  **Alternative**: If you find this too messy, consider using `teleport-agent`'s native metrics exported via `/metrics` endpoints built into Teleport itself, combined with `kube-state-metrics`. It's less feature-rich for container management but more secure and stable out-of-the-box.

We kept the Portainer setup because our ops team demands a unified UI for debugging containerized apps that don't fit standard Helm charts. Just remember to watch those token TTLs and keep an eye on that port 2376 traffic in your firewall logs.
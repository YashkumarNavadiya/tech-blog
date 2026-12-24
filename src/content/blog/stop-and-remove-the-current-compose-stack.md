---
title: Stop and remove the current compose stack
description: We recently hit the $50 node-hour mark on our staging environment where
  `docker compose up -d` simply became an unacceptable latency sink for developer
  feedback...
pubDate: '2026-12-24'
tags:
- engineering
- tech-blog
author: Yash
slug: stop-and-remove-the-current-compose-stack
---

We recently hit the $50 node-hour mark on our staging environment where `docker compose up -d` simply became an unacceptable latency sink for developer feedback loops. The shift from Compose to native Kubernetes CRDs with Octant isn't just about "going K8s-native"; it's about moving from a single-point-of-failure manifest file (your `docker-compose.yml`) to a declarative, version-controlled state model that survives node failures and allows for actual rolling updates without wiping local state.

Here is the implementation breakdown, the specific pain points we hit, and the config you can actually copy-paste to get started.

### The Architecture Shift
Docker Compose stores service health in the daemon's memory; it dies with the host. Kubernetes CRDs (specifically Deployment + Service objects) store state in the API server etcd. Octant acts as the bridge, providing a local UI to query this live state without needing `kubectl` for every micro-step.

**The Tradeoff:** You lose the simplicity of a single YAML file per environment initially. You gain separation of concerns: networking (`NetworkPolicy`), storage (`PersistentVolumeClaims`), and compute are managed independently. This means when you scale, you aren't just "adding boxes" to Compose; you are defining replicasets that survive taints/tolerations on different node groups.

### Step 1: The Cleanup
Before touching Kubernetes, clear your local Docker state to avoid conflicts if you run `docker compose` and `kind` or a kubeconfig side-by-side in development.

```bash
# Stop and remove the current compose stack
docker-compose down -v

# Remove leftover volumes to prevent stale data issues during migration
sudo rm -rf docker-compose/data/ 

# If using Kind, ensure the cluster is ready
kind delete cluster --name=mig-demo  # Only if deleting dev env
```

### Step 2: Manifest Strategy (The "Anti-Compose" Pattern)
Do not attempt to dump a massive YAML file into Kubernetes. It breaks `kubectl apply` and makes diffing in Git impossible. Instead, split your original `docker-compose.yml` into three logical files:

1.  `deployment.yaml`: Pods, containers, replicas, liveness probes.
2.  `service.yaml`: Load balancers, ingress routing rules.
3.  `storage.yaml`: PVCs and ConfigMaps (keep secrets outside the repo).

**Example conversion for a simple web app with Redis:**

*docker-compose.yml had:*
```yaml
version: '3'
services:
  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
  web:
    build: ./webapp
    depends_on:
      - redis
    environment:
      - REDIS_URL=redis://redis:6379
```

*kubernetes/deployment.yaml (Web App):*
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp-deploy
spec:
  selector:
    matchLabels:
      app: webapp
  replicas: 2 # Compose was implicit 1; K8s scales explicitly
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: myregistry/webapp:v1.2.3
        env:
        - name: REDIS_URL
          value: "redis://redis-headless:6379" # Using Headless service for Redis discovery
        ports:
        - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
      restartPolicy: Always # Explicit, unlike Compose which implies always
---
# kubernetes/service.yaml (Redis Headless for stateful connectivity)
apiVersion: v1
kind: Service
metadata:
  name: redis-headless
spec:
  clusterIP: None # Critical for StatefulSets or strict Pod-to-Pod DNS
  ports:
    - port: 6379
  selector:
    app: redis
```

**Critical Implementation Note:** Notice the `env` variable change. Docker Compose injects IPs based on network bridges. K8s requires explicit connection strings. If your app uses Docker's internal DNS (`service-name.service.docker.internal`), you must update your Helm values or manifests to use the standard K8s service FQDN (`service-name.namespace.svc.cluster.local`).

### Step 3: The Octant Setup
We chose Octant because it renders the raw API objects without the verbosity of `kubectl get all`. It's particularly useful when debugging complex sidecar patterns (e.g., Istio proxies or Log Collector agents) that Compose cannot express.

**Prerequisites:** You need Go installed and `opentelemetry-collector` running if you want logs integrated, but for basic state visualization, just the binary is enough.

```bash
# If not using go modules in this project, fetch the binary
curl -L https://github.com/vmware-tanzu/octant/releases/download/v0.18.2/octant-v0.18.2-linux-amd64.zip \
  | unzip -o && sudo mv octant /usr/local/bin/

# Authenticate once (optional but recommended for prod)
octant auth login --host <your-kubernetes-api-server-url> --token <token>

# Or if using Kind/Local, just point it to 127.0.0.1
octant serve --host 0.0.0.0 --port 8080
```

*   **Configuration Tip:** Octant reads from `~/.octant/config.json`. If you want a clean slate per project, create a workspace entry:
    ```json
    {
      "workspaces": [
        {
          "name": "migration-test",
          "type": "kubernetes",
          "config": {
            "context": "kind-mig-demo"
          }
        }
      ]
    }
    ```

### Step 4: Validation and Failure Modes
This is where most migrations fail. Here are the three specific failure modes we encountered and how we patched them.

#### Failure Mode A: The Volume Mount Desync
**Scenario:** You migrate a `volume:` definition in Compose to a PVC in K8s but forget to update the container's `mountPath` or the PVC accessMode.
**Symptom:** Pod enters `CrashLoopBackOff`. Logs show "No space left on device" (often because you mounted an RWX volume as RO, or vice versa, confusing the node storage driver).
**Fix:** Ensure your PVC has `accessModes: ["ReadWriteOnce"]` if it's a single-instance app, and your StatefulSet matches the `serviceName`. If using local-path-provisioner for dev, ensure the path exists on every node.
```bash
# Debug command to see actual mount points inside a failing pod
kubectl exec -it <pod-name> -- ls -la /var/lib/kubelet/pods/<pod-id>/volumes/
```

#### Failure Mode B: Service Discovery Latency
**Scenario:** Replacing the Compose network bridge with K8s Services.
**Symptom:** App starts, connects to DB, then fails because the service DNS record hasn't propagated in the kube-dns cache yet (usually 30-60 seconds), causing a connection timeout followed by an immediate retry loop.
**Fix:** Add initial delay probes that account for this. In our `deployment.yaml`:
```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 15 # Give DNS time to settle
```

#### Failure Mode C: Resource Quota Throttling
**Scenario:** Compose limits resources poorly; you migrate a heavy app thinking `docker memory limit: 1g` translates directly.
**Symptom:** Pod gets stuck in `ContainerCreating` or `ImagePullBackOff` because the node has hit its ephemeral storage limit, or it crashes immediately after OOMKill because you didn't set `resources.limits.memory`.
**Fix:** Explicitly define limits in the pod spec. Do not rely on defaults.
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "100m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

### The Reality Check
Migrating to CRDs + Octant is not a magic bullet for "simpler" deployments. It introduces operational overhead. You now need a CI/CD pipeline (ArgoCD, Flux, or simple GitOps with `apply`) to keep the cluster state in sync with your Git repo. Docker Compose files are ephemeral; K8s manifests are permanent until deleted.

If your app is stateless and runs on a single developer laptop for 90% of its life, Docker Compose might still be faster than booting a Kind cluster every day. But once you cross the threshold of needing persistent storage across restarts, multi-node scaling, or automated rollback capabilities (which `git revert` triggers instantly), the move is mathematically necessary.

Octant shines here by allowing you to visually inspect why an `Application` object failed to reconcile without writing a custom script to parse YAML events. It turns abstract API server logs into a navigable dashboard.
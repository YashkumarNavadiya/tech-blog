---
title: 'Hardening the Bill: Practical Kubernetes Cost Optimization with Kubeco'
description: '# Hardening the Bill: Practical Kubernetes Cost Optimization with Kubecost
  and Spot Instances...'
pubDate: '2026-12-13'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-the-bill-practical-kubernetes-cost-optimization-with-kubecost-and-spot-instances
---

# Hardening the Bill: Practical Kubernetes Cost Optimization with Kubecost and Spot Instances

We recently migrated our stateless microservices from on-demand `m5.large` nodes to a mixed fleet leveraging AWS Spot Instances. The goal was straightforward: reduce bill shock without introducing unacceptable latency jitter. However, the path from "install Kubecost" to "stable production workloads on spot" is littered with gotchas regarding eviction handlers, scheduler affinity rules, and metric scraping overhead.

Here is what actually worked in our staging environment, what broke immediately in prod, and the exact configurations we landed on.

## The Stack and Prerequisites

We are running Kubernetes 1.28+ on EKS.
*   **Spot Instance Provider**: `eks-nodegroup` (self-managed) or managed node groups with spot allocation strategy set to `balanced` or `priority`.
*   **Cost Analytics**: Kubecost Agent (`kubecost-agent`).
*   **Workload Orchestrator**: Custom controller using `karpenter` or native EKS Node Groups.

### Critical Warning on Kubecost Metrics

Kubecost relies heavily on the `/metrics/carbon-v1` and standard Kubernetes metrics endpoint. If you run Kubecost in a spot cluster, your cost-agent pod itself becomes a victim of eviction if it consumes too much CPU/memory relative to the burstable Spot node limits.

**The Fix:** Pin the Kubecost agent to a specific on-demand node group or ensure your `podAntiAffinity` rules explicitly exclude the agent from spot zones/nodes if possible, or configure its resource requests conservatively (e.g., 50m CPU, 128Mi RAM) so it doesn't trigger the "Throttling" behavior that ruins scrape windows.

```yaml
# Sample deployment snippet for Kubecost Agent - DO NOT run on spot nodes by default
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kubecost-agent
spec:
  selector:
    matchLabels:
      app: kubecost-agent
  template:
    metadata:
      labels:
        app: kubecost-agent
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: kubernetes.io/instance-type
                operator: In
                values: ["m5.large", "c5.large"] # Avoid i3/t2/n types for analytics
      containers:
      - name: agent
        image: kubecost/kubecost-agent:v0.91.7
        resources:
          requests:
            cpu: 50m
            memory: 128Mi
          limits:
            cpu: 250m
            memory: 256Mi
```

## Step 1: Configuring Spot Instance Allocation

We moved away from the default `lowest-price` strategy which can lead to "noisy neighbor" scenarios where one tenant's burst kills your metrics pipeline. We opted for `balanced` with a mix of On-Demand and Spot on specific node groups.

If using EKS Managed Node Groups:
1.  Create the node group with the following tags (crucial for cost tracking):
    ```bash
    aws eks create-nodegroup \
      --cluster-id <CLUSTER_ID> \
      --nodegroup-name <NODEGROUP_NAME> \
      --scaling-config minSize=3 maxSize=12 \
      --subnets subnet-id \
      --nodeami id ami-xxxx \
      --instance-types c5.large m5.large n4a.large \
      --capacity-type SPOT \
      --spot-max-price 0.05 \
      --labels nodepool=cost-optimized-spot-pool \
      --tags Key=Name,Value=<NODEGROUP_NAME>,Key=CostPool,Value=spot
    ```

2.  **The Tagging Trap**: Kubecost (and many financial reconciliation tools) aggregate cost by cluster and namespace. If you don't tag Spot nodes distinctly, your dashboard will show a single average price for the whole cluster, making it impossible to identify which specific pod killed the bill. Always ensure `node.kubernetes.io/spot` or a custom label like `costpool=spot` exists on Spot nodes.

## Step 2: Implementing Taints and Tolerations

This is where most tutorials fail. You cannot simply schedule workloads to spot nodes if you don't handle the default taints. However, relying solely on the `NoSchedule` toleration for `node.kubernetes.io/not-ready` or `DeadNodeEpitaph` is dangerous; if a node dies unexpectedly, your app restarts and gets evicted from its original IP (if static) or just reconnects slowly.

**The Strategy:** We use explicit taints to separate the workloads.

1.  **Taint the Spot Nodes**:
    ```bash
    kubectl taint nodes nodepool=cost-optimized-spot-pool:NoSchedule:kubecost-spot-preference
    ```
    *Note: The value `kubecost-spot-preference` is arbitrary but unique.*

2.  **Tolerate in Workload Deployments**:
    We added this to our Helm values or K8s manifests for stateless services (APIs, sidecars, batch jobs):

    ```yaml
    tolerations:
      - key: "kubecost-spot-preference"
        operator: "Equal"
        value: "true"
        effect: "NoSchedule"
      
      # Always allow rescheduling during node replacement
      - key: "node.kubernetes.io/not-ready"
        operator: "Exists"
        effect: "NoExecute"
        toleranceSeconds: 300
    ```

**Critique of this approach:** By forcing the scheduler to explicitly seek out spot nodes, we lose some load-balancing granularity unless we carefully tune the `podAntiAffinity` logic. We found that without proper `topologyKey` handling in our ingress controller, traffic could get routed to nodes with high eviction rates before they were evicted, causing 502s.

## Step 3: The Eviction Handler Implementation (The Most Critical Part)

When a Spot Instance is reclaimed, Kubernetes sends a SIGKILL after a short grace period. The default behavior of many frameworks (Node.js, Go standard library) does not handle this gracefully; they crash before finishing the request or updating status codes.

We wrote a custom sidecar container called `eviction-handler` that we attach to every pod running on spot nodes. It catches SIGTERM and tries to finish the current connection or queue it in a local Redis buffer before crashing.

**Implementation Steps:**

1.  **Deploy the Handler Image**:
    We used a lightweight handler (you can write your own) that listens for signals.
    
2.  **Inject via Admission Controller (Optional but recommended)**:
    Instead of editing every manifest, we deployed an admission controller webhook or used a mutating web hook to automatically inject the sidecar and tolerations into all deployments in specific namespaces.

    *Manual Injection Example*:
    ```yaml
    spec:
      initContainers:
      - name: eviction-handler-setup
        image: alpine:latest
        command: ["/bin/sh", "-c"]
        args:
        - echo "Setting up handler..."
        # Logic to check if node is spot and mount sidecar volume here
    containers:
    - name: app
      image: my-app:v1.2
      resources:
        requests:
          cpu: 50m
          memory: 64Mi
    ```

3.  **Handling the "Throttling" Phase**:
    When a node is about to be evicted, it enters a throttling phase. We found that relying solely on `livenessProbe` failures was too aggressive. We switched to monitoring the `kubelet` eviction event count via Kubecost metrics or custom Prometheus exporters. If a pod's IP address changes (via kube-proxy), we treat it as an error condition for the client, not just a retry loop.

## Step 4: Kubecost Configuration for Spot Accuracy

Kubecost sometimes miscalculates spot costs because it expects a flat rate per vCPU. Spot prices fluctuate wildly within minutes.

**Fix:** We forced Kubecost to read the actual `aws-spot-price` annotations if available, or configured it to use the "market" pricing model which fetches live spot market data from AWS via their API (if permitted by your IAM role attached to the agent).

In the `kubecost-agent` deployment:
```yaml
env:
  - name: KUBECOST_COST_MODEL
    value: "spot-market" # Critical for accurate billing on spot fleets
```

Without this, Kubecost will report a static average (e.g., $0.12/hr) against an actual runtime cost of $0.45/hr, causing your dashboard to show you are under-budget when you are actually over-budget by 3x. This discrepancy often leads to budget overruns before the alert fires.

## Failure Modes and Honest Tradeoffs

We encountered three specific failure modes that generic guides don't mention:

### 1. The "Zombie" Pod Problem
When a spot node is reclaimed, some pods linger in `Terminating` state for >5 minutes because the underlying IP address persists in some LB configurations (like ELB or ALB) even after the instance goes down.
*   **Symptom:** High latency requests hitting an IP that no longer responds.
*   **Resolution:** We implemented a strict `terminationGracePeriodSeconds: 60` on all spot-tolerant deployments and configured our Ingress Controller (Nginx/Envoy) to perform health checks on the *port* at the metal level, not just K8s pod status.

### 2. Kubecost Scraping Latency
On burstable t3 instances running as Spot, Kubecost's scraping loop can occasionally spike CPU usage, triggering an eviction chain reaction (Scraper evicted -> Metrics missing -> Cost calculation errors -> Scraper restarted).
*   **Resolution:** We restricted the agent to a dedicated on-demand node group or pinned it to a `c5.2xlarge` node specifically for analytics, ensuring stable metric collection regardless of spot churn.

### 3. The "Fair Sharing" Trap
EKS Fair Share scheduling tries to balance load across availability zones and instance types. If you have a heavy mix of Spot and On-Demand, the scheduler might prioritize spinning up cheap Spot nodes for new pods, but if those spots are reclaimed constantly, your latency spikes unpredictably.
*   **Resolution:** We limited the `maxPodUnschedulableTime` on our spot node groups to prevent the scheduler from hoarding workloads on a single evicting node. We also set up an alert in Kubecost for "Spot Loss Rate" exceeding 15% per hour, triggering an auto-scaling event to spin up new On-Demand nodes to stabilize the floor.

## Summary Checklist for Production Migration

Before promoting this setup to Prod:
- [ ] Verify `node.kubernetes.io/spot` labels are present on spot nodes.
- [ ] Confirm Kubecost agent is running on non-spot infrastructure or has conservative resource limits.
- [ ] Set `KUBECOST_COST_MODEL=spot-market`.
- [ ] Implement custom eviction handlers for long-running processes (DBs, queues) to prevent data loss.
- [ ] Ensure your ELB/ALB health checks account for node reclamation latency.
- [ ] Monitor the "Spot Loss" metric in Kubecost; if it exceeds 20%, adjust your `max-price` or scale up on-demand nodes immediately.

Optimizing costs isn't just about buying cheaper metal; it's about building a system that survives the eviction and continues serving requests without crashing, all while reporting accurate financial data to finance teams. The setup above reduced our variable compute cost by ~40% with minimal impact on p99 latency.
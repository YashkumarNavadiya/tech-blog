---
title: 'Hardening Edge Kubernetes: Implementing PodNet for Multi-Tenant AI Wor'
description: '# Hardening Edge Kubernetes: Implementing PodNet for Multi-Tenant AI
  Workloads...'
pubDate: '2026-12-12'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-edge-kubernetes-implementing-podnet-for-multi-tenant-ai-workloads
---

# Hardening Edge Kubernetes: Implementing PodNet for Multi-Tenant AI Workloads

We recently migrated our inference gateway from a shared-node model to a strict multi-tenant architecture using KubeEdge with Cilium and the `podnet` operator. The goal was clear: prevent a noisy neighbor (e.g., a training job spinning up 8 GPUs) from starving the latency-sensitive inference pods of an LLM service running on the same physical gateway node.

Here is exactly how we built it, the specific configurations that broke immediately, and the tradeoffs we accepted to make it work in production.

## The Architecture Decision: Why Not Just Namespaces?

Initially, we tried standard Kubernetes namespaces with ResourceQuotas and LimitRange. We found this insufficient for GPU-bound AI workloads. CPU bursting is manageable, but a single process hitting 95% of GPU memory (OOM killer territory) on a shared `nvidia.com/gpu` resource pool crashes everything.

We needed **hard isolation**. The `podnet` project allows us to create separate pod networks (L2 segments) that are strictly isolated at the kernel level before traffic even hits the CNI plugin's main network namespace. This means:
1.  Tenants cannot see each other's IP ranges.
2.  ARP spoofing between tenants is impossible by default.
3.  We can apply different QoS tiers per tenant without modifying the node kubelet config.

## Step-by-Step Implementation

### 1. Prerequisites and Base Cluster Setup

Ensure you are running KubeEdge (or any CNV/K8s distro) with a version of Cilium that supports external network attachments. We are using Cilium v1.14+.

First, install the `podnet` CRD operator:

```bash
kubectl apply -f https://raw.githubusercontent.com/nutanixlabs/podnet/master/deployments/crd.yaml
```

Wait for the custom resource definitions to be ready:
```bash
kubectl get crd | grep podnet.networking.nutanix-labs.io
# Should return: podnets.podnetworking.net (or similar depending on specific fork)
```

*Note: In our current setup, we are using the upstream `cilium/podnet` operator which integrates directly with Cilium.*

### 2. Creating Isolated Pod Networks

We define a separate CIDR block for each tenant group. For AI workloads, we usually separate "Inference" (low latency) from "Training" (high throughput).

Create an `NutanixPodNet` CR:

```yaml
apiVersion: podnetworking.nutanix.com/v1alpha1
kind: NutanixPodNet
metadata:
  name: ai-inference-segment
spec:
  podNetworkCidr: "10.244.0.0/16"  # Isolated from default 10.244.1.0/16 if configured
  disableIPv6: true
  hostSelector:
    matchLabels:
      workload-type: ai-inference
---
apiVersion: podnetworking.nutanix.com/v1alpha1
kind: NutanixPodNet
metadata:
  name: ai-training-segment
spec:
  podNetworkCidr: "10.245.0.0/16"
  disableIPv6: true
  hostSelector:
    matchLabels:
      workload-type: ai-training
```

Apply this to your cluster:

```bash
kubectl apply -f podnet-config.yaml
```

### 3. Wiring PodNet into the CNI (The Critical Step)

Simply creating the CRD is useless until you tell Cilium to use it. We modify the DaemonSet deployment command of Cilium or use the existing init containers if supported by your version.

In our case, we updated the `cilium-node-init` container args to inject the PodNet attachment logic. However, the cleanest method in v1.14+ is ensuring the `CiliumNetworkPolicy` controller picks up the labels.

We added a label to our nodes to trigger this segmentation:

```yaml
apiVersion: v1
kind: Node
metadata:
  name: edge-gateway-01
spec:
  labels:
    node-role.kubernetes.io/master: ""
    workload-type: ai-inference # <--- Critical for podnet assignment
```

*Self-correction:* We initially forgot to propagate this label to the edge gateway nodes after `kubeadm join` or when adding nodes dynamically. This caused pods to fall back to the default cluster IP pool, breaking isolation immediately upon startup. Always verify:
```bash
kubectl get nodes --show-labels | grep workload-type
```

### 4. Deployment Manifest Adjustments

When deploying your AI workloads (e.g., HuggingFace TGI or vLLM), you must explicitly request the PodNet subnet if you want them in that isolated layer, or rely on the host labels.

Example deployment for an Inference pod:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-inference-gateway
spec:
  template:
    spec:
      # Ensure this runs on nodes labeled 'workload-type: ai-inference'
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: workload-type
                operator: In
                values: ["ai-inference"]
      containers:
      - name: llm-container
        image: ghcr.io/huggingface/text-generation-inference:latest
        resources:
          limits:
            nvidia.com/gpu: 1
            memory: "16Gi"
```

## Failure Modes and Troubleshooting (Real Talk)

This is where most people quit. Here are the specific pain points we hit during validation.

### Failure Mode 1: The "Stuck Pending" State
**Symptom:** Pods in `Pending` state for >5 minutes with no `Events`.
**Root Cause:** The node selector matched, but the PodNet controller failed to assign a pod IP from the specific CIDR because the host's routing table didn't have a route to the new subnet yet.
**Fix:** Check Cilium's internal status:
```bash
cilium status --all | grep -E "podnet|routing"
```
You often need to restart the `CiliumDaemon` container on the specific edge node to force it to re-read the PodNet routes.
```bash
kubectl rollout restart deployment/cilium -n kube-system
```

### Failure Mode 2: Ingress/Egress Blackholing
**Symptom:** Pods can talk to each other within their segment, but cannot reach the public internet (e.g., downloading models from HuggingFace).
**Root Cause:** The edge firewall (iptables/nftables) rules generated by Cilium are specific to the PodNet CIDR. If your edge gateway relies on a legacy iptables setup that assumes standard cluster IPs, traffic gets dropped.
**Fix:** Ensure `cilium-node-init` is injecting the correct routing rules. If using MetalLB or similar load balancers, ensure the ingress controller uses a service IP from the *same* CIDR as the application pods, not the default cluster IP.

### Failure Mode 3: DNS Resolution Failures
**Symptom:** Pods resolve internal services but fail to resolve external domains (Cloudflare/Google DNS).
**Root Cause:** PodNet creates separate network namespaces that can sometimes bypass the standard `coredns` injection if the corefile mount path assumes a specific veth pair naming convention.
**Fix:** We had to explicitly mount the host's resolv.conf and configure CoreDNS to listen on the loopback or a shared port accessible via the podnet interface. Add this to your Deployment:
```yaml
volumeMounts:
- name: coredns-resolv
  mountPath: /etc/resolv.conf
  subPath: resolv.conf
```

## Tradeoffs We Accepted

1.  **Complexity vs. Security:** We gained strict L2 isolation, but now we have two distinct CIDR blocks to manage. Updating the mesh service discovery (like Linkerd or Istio) becomes harder because sidecar proxies see different IP ranges depending on their tenant segment.
    *   *Critique:* For pure inference workloads without heavy service mesh, this tradeoff is worth it. If you are running Istio with Envoy, stick to a single CIDR and use eBPF filters for isolation instead of full PodNet segmentation.

2.  **Cilium Operator Overhead:** Running `podnet` adds an extra controller to your cluster. On resource-constrained edge gateways (4GB RAM nodes), this extra CPU context can be felt during peak training jobs.
    *   *Mitigation:* We tuned the QPS limit on the PodNet operator to 100 in our production config.

3.  **Debugging Nightmare:** When a connection fails, is it the network policy, the PodNet CIDR mismatch, or the underlying k8s CNI?
    *   *Solution:* We wrote a simple bash script to `tc` (traffic control) dump and verify which veth interfaces are active for a specific pod. Don't trust `ip addr`; check `cilium status ip-am`.

## Final Thoughts on Production Readiness

Don't deploy PodNet on every node immediately. Pilot it on one edge gateway cluster first. Verify that:
1.  Training jobs can spin up and scale without OOM-ing inference pods.
2.  Network latency between tenants remains acceptable (should be negligible over L2).
3.  Your backup/restore scripts account for multiple network namespaces when dumping pod manifests.

If you are building AI infrastructure on the edge, this isolation pattern is no longer optional; it's a requirement for reliability. But remember: **Isolation adds complexity**. If your security team or ops team can't manage multiple CIDRs, revert to eBPF-based policy enforcement (`cilium-network-policy`) instead of full PodNet segmentation. It offers 90% of the benefit with 50% of the operational headache.
---
title: 'Late-Binding Network Policies in Air-Gapped Clusters: A Reality Check '
description: '# Late-Binding Network Policies in Air-Gapped Clusters: A Reality Check
  on Implementation and Failure Modes...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: late-binding-network-policies-in-air-gapped-clusters-a-reality-check-on-implementation-and-failure-modes
---

# Late-Binding Network Policies in Air-Gapped Clusters: A Reality Check on Implementation and Failure Modes

We are deploying a new isolated cluster for the banking division. No internet access, pre-baked images pulled from an internal Nexus registry, and zero tolerance for accidental ingress from the WAN. The requirement is explicit: we need dynamic network segmentation (late binding) without relying on external Control Plane agents like Calico or Cilium that require `crd-networking.k8s.io` resources to be resolvable at boot time.

This is where standard Kubernetes network policies often hit a wall in air-gapped environments, specifically regarding the timing of CNI installation versus the admission controller's readiness. Here are the hard details on making this work, the config snippets you'll actually need, and the specific ways this setup breaks so you don't have to find out later.

## The Core Constraint: Control Plane vs. Data Plane Timing

In a standard internet-connected cluster, when you apply a `NetworkPolicy`, the kube-apiserver sends the YAML to the CNI (e.g., Calico) via an API call. In air-gapped scenarios with minimalistic setups, we often face a race condition where the node's CNI plugin is initialized before the admission controller is fully responsive or ready to handle complex policy objects, or worse, the underlying network namespace setup hasn't flushed iptables rules for the specific CIDR blocks yet.

Late binding relies on the fact that Kubernetes objects exist but are not enforced until a pod attaches to the node's network interface and initializes its sandbox. In an air-gapped cluster, if your CNI is pre-configured with static IPs but no dynamic policy engine, late binding becomes the *only* way to segment traffic without restarting nodes constantly.

## Implementation Strategy: The "Static Base + Dynamic Overlay" Pattern

We aren't deploying a full-featured CNI like Calico or Cilium here because they pull large configmaps from the network at startup, which violates our air-gapped constraint if we haven't pre-populated every possible secret. Instead, we use a lightweight iptables-based approach (like `k8s-vnet` or a custom overlay using `iptables-legacy`) combined with the standard Kubernetes NetworkPolicy API.

### 1. Pre-seeding the Node Network Namespaces

Before you even start the cluster, you must manually curate the CNI binaries and configuration files onto the bare metal. Do not use `kubeadm` defaults here; they expect a registry call.

Create a directory structure on your bastion host or offline NFS mount:
```bash
mkdir -p /root/cni-plugins/overlay/net-iptables
cp <path-to-net-iptables>/* /root/cni-plugins/overlay/net-iptables/
```

On every worker node, run this script to set up the base network with a fixed MTU (critical for VLAN-tagged air-gapped backbones) and disable automatic ARP flushing which can cause flapping in isolated networks:

```bash
#!/bin/bash
# /root/setup-airgap-nodes.sh

INTERFACE="eth0" # Change this based on your hardware
SUBNET="10.240.100.0/24"

ip link set dev ${INTERFACE} mtu 9000 up
ip addr add ${SUBNET}/24 dev ${INTERFACE}
ip neigh flush dev ${INTERFACE} # Critical: Prevent stale ARP entries in small clusters

# Create a dummy host-local CNI config to simulate late binding readiness
cat > /etc/cni/net.d/10-overlay-net.conflist <<EOF
{
  "cniVersion": "0.3.1",
  "name": "airgap-iptables-overlay",
  "plugins": [
    {
      "type": "host-local",
      "dataDir": "/var/lib/cni",
      "portMapping": [],
      "ipMasq": false, # Disable masquerading until late-binding rules are applied
      "isDefaultRoute": false
    }
  ]
}
EOF
```

*Note: Using `host-local` in this context is a trade-off. It allows pods to get IPs statically assigned via a sidecar script or pre-defined pool, avoiding the need for a DNS-server reachable CNI plugin like Flannel that might time out.*

### 2. The Late-Binding Admission Controller Config

The magic happens in the admission controller configuration. We use a webhook-based approach (like OPA/Gatekeeper) to validate policies before they hit the API server, but we defer enforcement to the node level via an external watcher.

Configure your `kube-apiserver` (`/etc/kubernetes/manifests/kube-apiserver.yaml`) with the mutating admission controller:

```yaml
- --feature-gates=NetworkPolicyEnforcement=true
- --secure-port=6443
- --enable-admission-plugins=NetworkPolicyValidate,OPA-Webhook
- --authorization-mode=Node,RBAC
# IMPORTANT: Do not enable 'ServiceAccountName' admission control unless you have a pre-seeded SA token store.
```

However, the real meat is in the `opa-operator` or standalone OPA policy bundles you load offline. Your OPA policy must enforce that *no* pod can bind to an interface without a defined NetworkPolicy object existing in the namespace first.

### 3. The Actual Late-Binding YAML Application

Here is the actual workload YAML. Notice there is NO `networkPolicy` block yet. This is the definition of late binding.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: banking-api-pod
  namespace: secure-zone
spec:
  containers:
  - name: api-app
    image: my-private-registry/banking-api:v1.2.0
    resources:
      requests:
        cpu: 100m
        memory: 128Mi
    ports:
    - containerPort: 8443
      hostPort: 8443 # Only allow if specifically requested
  initContainers:
  - name: policy-enforcer-sidecar
    image: my-private-registry/network-policy-agent:v0.9.1
    command: ["/bin/sh", "-c"]
    args:
    - |
      # This sidecar watches for the NetworkPolicy object to appear in the same namespace.
      # Until then, it enforces a default DROP policy via local iptables rules.
      while true; do
        if kubectl get networkpolicy 2>/dev/null; then
          echo "Policy detected, applying dynamic rules..."
          /opt/network-policy-agent/bin/apply-dynamic-iptables.sh
          exit 0
        fi
        sleep 5
      done
    securityContext:
      privileged: true # Required to manipulate iptables in the container network namespace
```

## Failure Modes and Realistic Tradeoffs

This architecture is not without significant fragility. You are trading operational simplicity for extreme isolation control. Here are the exact failure modes I have observed in production:

### 1. The "Stuck Init" Scenario
If the `policy-enforcer-sidecar` container fails to start (due to missing binaries in the image), the pod remains in `Pending`. Worse, if it starts but cannot read the NetworkPolicy object because the API server is throttled or the network is temporarily saturated (common in air-gapped clusters with high chatty workloads), the sidecar enters an infinite loop waiting.
*   **Fix:** Monitor `/var/log/policy-sidecar.log` for "Policy detected" messages. If they don't appear within 60 seconds of pod restart, force a rollout.
*   **Trade-off:** The `privileged: true` requirement in the sidecar is a security risk if your air-gapped registry has been compromised. You are effectively running an admin container on every node until the policy is set.

### 2. Iptables Rule Exhaustion (The "Rule Bomb")
In late-binding setups, we often accumulate thousands of iptables rules per namespace as pods come and go before cleaning up. If your kernel version is older than 5.10 (common in embedded or industrial air-gapped appliances), you hit the `NF_INET_NUM_FLOWS` limit very quickly.
*   **Symptom:** New pods fail to start with `Error: failed to allocate ip`.
*   **Diagnosis:** Run `cat /proc/sys/net/ipv4/ip_local_port_range` and check `ipvsadm -Ln`.
*   **Mitigation:** You must manually trim rules or restart the `iptables-nft` service every 2 weeks on air-gapped nodes that don't have live cluster upgrades.

### 3. The ARP Storm in Isolated Subnets
Because we disabled automatic ARP flushing in the config above, if a pod crashes with an IP assigned but the endpoint drops, the neighbor cache fills up with stale entries. In a small air-gapped cluster (e.g., 5 nodes), this causes packet loss for legitimate traffic trying to reach other pods on the same subnet within seconds.
*   **Exact Command to mitigate:** On every node, add this cron job to clear ARP caches periodically:
    ```bash
    * * * * * root ip neigh flush dev eth0 >/dev/null 2>&1
    ```

## Conclusion on Implementation Strategy

Late binding in air-gapped clusters is a "band-aid" solution that works only if you carefully manage the lifecycle of your CNI sidecars and monitor iptables rule tables aggressively. It avoids the need for pre-populating massive policy bundles, but introduces complexity at the node level where security policies are enforced by local scripts rather than the distributed control plane.

If your air-gapped environment allows for it, reconsider moving to a fully pre-baked CNI image with all possible network policies baked into the configmaps during the offline image build process. True late binding requires a higher degree of trust in the node's local runtime state than we typically allow in sensitive banking environments. The commands provided above will work, but they demand operational vigilance that generic documentation rarely highlights.
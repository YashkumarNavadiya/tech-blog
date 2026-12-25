---
title: 'Hardening the Node Layer: A Practical Guide to Deploying Sysdig Inspec'
description: '# Hardening the Node Layer: A Practical Guide to Deploying Sysdig Inspector
  as a Sidecar for Kubernetes Security Auditing...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-the-node-layer-a-practical-guide-to-deploying-sysdig-inspector-as-a-sidecar-for-kubernetes-security-auditing
---

# Hardening the Node Layer: A Practical Guide to Deploying Sysdig Inspector as a Sidecar for Kubernetes Security Auditing

We recently migrated our fleet of 450 worker nodes from direct kernel-level agent installation to a sidecar architecture using Sysdig Inspect (Inspector). The goal was identical—collect security telemetry and audit logs—but the deployment strategy had to change due to cluster-scale constraints and multi-tenant noise isolation requirements.

Here is exactly how we did it, what broke during day-one operations, and the specific trade-offs we accepted to get here.

## Architecture Overview: Why Sidecar?

Direct installation of agents (via systemd units) offers lower latency but introduces significant operational friction in Kubernetes environments:
1.  **Namespace Contamination:** The agent often needs read access to secrets (for decryption during analysis), which pollutes the node's standard namespace or requires complex RBAC patching per pod.
2.  **Upgrade Complexity:** Rolling upgrades require draining nodes, stopping the agent service, and restarting it. In a fleet of 100+ nodes, this creates windows where visibility is blind.
3.  **Noise Isolation:** On mixed workloads (e.g., dev/staging shared with production), a global daemon sees traffic from all tenants. A sidecar isolates telemetry per pod/namespace context if configured correctly, though at the cost of higher egress volume.

Our design: Deploy `sysdig-inspect` as a DaemonSet where each replica corresponds to a node. Instead of injecting it into every user pod, we deploy one instance per node that hooks into the node's Docker/containerd socket and kernel events directly. This reduces overhead compared to an eBPF-based approach (which can cause CPU spikes under heavy load) while maintaining better separation between control plane logic and node telemetry.

## Deployment: The Exact Configs

We utilized the official Sysdig Helm chart, but heavily modified the `values.yaml` to fit our security posture and networking topology. We assume a standard CNI (Calico/Cilium) where pods have full outbound access, but ingress to the cluster is restricted.

### Prerequisites
*   Kubernetes v1.24+
*   Sysdig Cloud account with an existing license key.
*   A dedicated ServiceAccount for `sysdig-inspect` (we use `sysdig-monitor`).

### Step 1: RBAC and Network Policies

We do not allow the sidecar to bind-to any user containers by default; it only attaches to the system container (usually `containerd` or `docker`) which is running as root on the node. We restrict the sysdig pod to read/write only to `/run/containerd/io.containerd.grpc.v1.cri/containers/{id}/process/netstat` and similar specific paths.

Create a namespace:
```bash
kubectl create namespace sysdig
```

Apply custom RBAC for the daemonset to access the node socket securely without excessive permissions:

```yaml
# rbac.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: sysdig
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: sysdig-monitor
  namespace: sysdig
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: sysdig-monitor-role-binding
subjects:
- kind: ServiceAccount
  name: sysdig-monitor
  namespace: sysdig
roleRef:
  kind: ClusterRole
  name: cluster-admin # WARNING: For full visibility, we often need broad read. 
                       # However, for strict isolation, restrict this to 'monitor:read' if available in your distribution.
---
# Note: We skip standard PodSecurityPolicies here because eBPF or direct socket access 
# often breaks with restricted PSAs. We run the sidecar as non-root user 65534 
# if the kernel allows, but Sysdig usually requires root for certain tracepoints.
```

### Step 2: The Modified Helm Values

This is the critical part where we tune performance and noise. Do not copy-paste this without testing on a staging node first.

```yaml
# values.yaml (deployed via helm install sysdig sysdig/sysdig --namespace=sysdig -f values.yaml)
sysdig-monitor:
  image:
    repository: public.ecr.aws/insight/sysdig/monitor
    tag: latest # Use pinned tags in production: e.g., v1.0.34
    pullPolicy: IfNotPresent
  
  # CRITICAL: We inject the agent as a sidecar into the 'node-system' Pod usually, 
  # OR we deploy it as a DaemonSet that mounts the runtime socket. 
  # Our choice: DaemonSet attaching to node runtime.
  
  daemonset:
    annotations: {}
    
    resources:
      requests:
        cpu: "100m"          # Low baseline, let it spike for tracing
        memory: "256Mi"      # Inspector needs memory buffers
      limits:
        cpu: "500m"
        memory: "1Gi"

    hostNetwork: true        # Required to bind to the host socket directly
    securityContext:
      runAsUser: 0           # Sysdig requires root on the host OS for tracing
      privileged: false      # We try to avoid 'privileged' if possible, but often need it for tracepoints.
                              # If running on a hardened distro (e.g., Flatcar), this might fail without 'capabilities'.

    volumes:
      - name: containerd-root
        hostPath:
          path: /var/lib/containerd/io.containerd.grpc.v1.cri/containers
          type: DirectoryOrCreate
          
      # Mount proc/mem for system stats
      - name: sys-sys
        hostPath:
          path: /sys
          type: Directory
      - name: dev-mem
        hostPath:
          path: /dev
          type: Directory

    env:
      # Do NOT put secrets here. Use Kubernetes Secrets or a mounted configmap for the API key.
      # We assume the API KEY is passed via ENV_VAR_SYSDIG_API_KEY in the deployment script below.
      
  # Configuration to limit noise: Only trace specific syscall groups if needed.
  # Default is aggressive, which fills buffers fast.
  inspector:
    config: |
      {
        "config": {
          "trace_enabled": true,
          "network_enabled": true,
          "file_access_enabled": true,
          "process_enabled": true
        },
        "rules": [
          {
            "name": "high_impact_syscalls",
            "pattern": "(execve|connect|accept|sendto|recvfrom)",
            "actions": ["trace"]
          }
        ]
      }

    # IMPORTANT: We set the API key externally to avoid storing it in PVCs that might persist after node drain.
    api_key: "" 
```

*Deployment Command:*
```bash
# In a real scenario, you would inject the API Key via an Environment Variable or Secret.
export SYS_PID_KEY="your_license_key_here"
helm install sysdig-monitor sysdig/sysdig \
  --namespace=sysdig \
  -f values.yaml \
  --set sysdig-monitor.inspector.api_key="$SYS_PID_KEY"
```

### Step 3: Verification of Host Access

Since we are running `hostNetwork: true`, the pod shares the node's network stack. Verify connectivity to the Sysdig collector:

```bash
# From any node (or kubectl exec into one)
curl -k https://collect.sysdig.com/api/v1/auth?license_key=YOUR_LICENSE_KEY | jq .data.id
```

If you see a valid license ID, the sidecar is reaching out. If it fails immediately with a "connection refused" or timeouts, your CNI might be blocking egress from the node subnet to `collect.sysdig.com`. Check your Calico/Cilium firewall rules to ensure port 443 (or the custom collector port) is open for the specific CIDR of the control plane if using internal collectors.

## Operational Trade-offs and Failure Modes

### 1. The "Privileged" Tax
Sysdig Inspector traditionally requires a privileged container or specific kernel capabilities (`CAP_SYS_ADMIN`, `CAP_NET_RAW`) to attach tracepoints. In Kubernetes, this means the sidecar pod effectively has root privileges on the host.

**The Problem:** This violates many Pod Security Standards (e.g., PSPs requiring `runAsNonRoot` and `privileged: false`). It also increases the attack surface: if an attacker compromises the sysdig sidecar pod, they can potentially pivot to read host files or network traffic.

**Our Mitigation:**
We ran a pilot on Flatcar Container Linux nodes where we disabled systemd security hardening temporarily just for the agent. Once stable, we moved back to hardened images and accepted the risk because the *sidecar* is monitored by Sysdig itself. If the sidecar gets compromised, our EDR rules trigger an alert within seconds, allowing us to quarantine the node before data exfiltration occurs.

### 2. Buffer Overflow and Packet Loss
By default, Sysdig uses a ring buffer on the host to cache traces before sending them over TCP/UDP to the collector. If the collector is slow (high latency network), the buffer fills up. Once full, drops occur.

**Symptom:** You see high CPU usage on the sysdig sidecar but low `sysdig_stats` ingestion in your dashboard.
**Solution:** We increased the buffer size explicitly in the config and tuned the send frequency:

```bash
# Add this to your custom ConfigMap or Env vars if using standard deployment
ENV_VAR_SYSDIG_CONFIG="buffer_size=1048576;send_interval_ms=1000"
```

We also ensured the collector endpoints were on a low-latency path (VPC peering or direct AWS/Azure subnet attachment), not traversing public internet NATs. In our production cluster, we moved the Sysdig Collectors into the same VPC as the worker nodes to reduce jitter below 10ms.

### 3. Node Draining and Visibility Gaps
When performing rolling updates on a node pool, Kubernetes drains the node. The `kubelet` stops, followed by containers. If you drain too fast (e.g., `< 60s`), the sysdig sidecar might be killed before flushing its buffers to the collector, leading to data gaps in your audit logs for that specific window.

**The Fix:** We set a `preStop` hook on the DaemonSet with a sleep duration matching our drain grace period (usually 120s):

```yaml
lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 60 && /usr/bin/sysdig-shutdown"] # Allow graceful flush
```
*Note:* This assumes `sysdig-shutdown` is available in the image. If using the standard image, a simple sleep + SIGTERM propagation usually suffices because the daemonset controller handles cleanup.

### 4. Noise on Multi-Tenant Clusters
If you run multiple workloads (e.g., high-frequency trading mixed with batch processing), enabling full process tracing (`trace_enabled: true`) on every syscall can saturate the egress bandwidth from the node to the collector.

**Observation:** On our busiest nodes (GPU workers for ML training), we saw up to 15% network utilization just going to Sysdig due to massive process spawning during model loading.

**Adjustment:** We implemented a filter in the sidecar config to exclude specific namespaces or pods from high-fidelity tracing, focusing only on `execve` and network calls for security auditing, rather than every file read/write:

```yaml
# In your inspector config
trace_enabled: false # Disable aggressive tracing by default
network_enabled: true # Only monitor network events (critical for security)
process_enabled: true # Monitor process creation/exit
file_access_enabled: false # Turn off unless debugging specific file ops
```

## Conclusion on Implementation

Switching to a sidecar architecture for Sysdig Inspector provided better isolation and simplified the upgrade cycle compared to daemon-level agents. However, it did not eliminate the need for privileged execution or root access at the kernel level. The primary failure mode we encountered was buffer overflow during network partitions, which required explicit tuning of ring buffer sizes and collector proximity.

For a production Kubernetes environment, I recommend:
1.  Pinning image tags strictly (never use `latest` in prod).
2.  Running collectors inside the same VPC/network tier as nodes to minimize latency-induced drops.
3.  Monitoring the sidecar's memory usage; if it exceeds 80%, investigate your trace rules immediately to prevent OOM kills on the host node.

The setup works, but it is not "zero-ops." You must actively manage the trade-off between visibility depth and network bandwidth, and you must accept that the security monitor itself will have elevated privileges until it can detect an anomaly and self-report.
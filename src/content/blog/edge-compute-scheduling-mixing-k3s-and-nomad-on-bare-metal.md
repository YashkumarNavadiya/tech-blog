---
title: 'Edge Compute Scheduling: Mixing K3s and Nomad on Bare Metal'
description: '# Edge Compute Scheduling: Mixing K3s and Nomad on Bare Metal...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: edge-compute-scheduling-mixing-k3s-and-nomad-on-bare-metal
---

# Edge Compute Scheduling: Mixing K3s and Nomad on Bare Metal

We just finished a proof-of-concept last week where we needed to run three distinct workload types on the same edge nodes: stateless API gateways (Kubernetes), long-lived background processing jobs (Nomad CNI-sidecar), and a legacy Java monolith that refused to be containerized. The architecture settled on a "shared node, isolated schedulers" model. Here are the exact commands, configuration snippets, failure modes we hit, and why I regret two specific design choices.

## Hardware and OS Baseline

We ran this on a set of Dell PowerEdge R640s (2x Intel Xeon E-2288G, 64GB RAM, dual 10GbE). The OS was Ubuntu 22.04 LTS.
*Note: Edge metal is rarely "clean install" in production. We mounted an encrypted LVM root on `/dev/disk/by-id/...` and used `systemd-boot` for boot loader management to avoid GRUB complications with hardware ECC memory.*

## The Control Plane Topology

We did not try to run a distributed etcd cluster (too complex for 5-10 node edge clusters). Instead, we used:
1.  **K3s** running on all nodes in `agent` mode, except for one elected master which runs `server`.
2.  **Nomad** running as a standalone binary on the same nodes, communicating with Consul (which we also ran as a Nomad service).

### Installing K3s (The Control Plane)

We installed K3s to manage the CRI containers (Docker/Containerd), networking (CNI), and standard K8s workloads.

```bash
curl -sfL https://get.k3s.io | sh -
# This installs etcd, kube-apiserver, etc., on /var/lib/rancher/k3s/server
# We mounted our persistent storage at /var/lib/kubelet to avoid overlayFS issues on older ext4
```

To allow Nomad and K8s pods to share network namespaces effectively without conflict, we configured K3s to use `flannel` or `canal` CNI. In our case, `calico` (vxlan) was chosen for better edge segmentation.

### Installing Nomad (The Job Scheduler)

Nomad doesn't care about Kubernetes. It needs its own Consul data directory. We installed it systemically to ensure it survives K3s reboots or node joins/leaves.

```bash
# Install Nomad via official tarball, extract to /opt/nomad
wget https://releases.hashicorp.com/nomad/$(curl -s https://releases.hashicorp.com/nomad/index.json | jq -r '.[] | select(.version== "1.8.4") | "\(.version)-\(.os_name)"' | head -1)/*.linux-amd64.zip \
  -O /tmp/nomad.zip && unzip /tmp/nomad.zip -d /opt/nomad

# Setup systemd unit
ln -s /opt/nomad/bin/nomad /usr/local/bin/nomad
mkdir -p /etc/nomad.d /var/lib/nomad /var/log/nomad
```

### Configuring Consul and Nomad as Services

We used `nomad-pack` to deploy the control plane stack directly onto the K3s nodes. This keeps the infrastructure declarative rather than manual init scripts.

**Nomad HCL Configuration (`nomad.hcl`):**
```hcl
datacenters {
  name = "edge-a"
}

node {
  replace_on_destroy = true
}

server {
  enabled = true
  data_dir = "/var/lib/nomad"
}

agent {
  config_file = "/opt/nomad/client.nomad.hcl"
}

service {
  name = "consul-server"
  kind = "consul"
  port_map = {
    http: 8500
  }
  env {
    CONFIG_FILE = "/etc/nomad.d/consul.conf"
  }
  meta {
    consul_addr = "${var.cluster_dns}"
  }
}
```

## Workload Integration Strategies

The main challenge wasn't installing them; it was deciding *how* to run workloads. We ended up with three patterns:

### 1. Native K8s Workloads (Standard)
Deployed via `kubectl`. These run on the CRI layer provided by K3s. No special config needed, but you must label nodes or use taints if you want to restrict them.

```bash
# Example: Deploy a simple API
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: edge-api
spec:
  containers:
  - name: nginx
    image: nginx:alpine
  restartPolicy: Always
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: edge-api
spec:
  replicas: 2
  template:
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
EOF
```

### 2. Nomad Native Workloads (Java Monolith)
For the Java app, we used a single Exec job with the HCL manifest stored in a Git repo, pulled via `nomad agent -dev` or managed by Consul Vault.

```hcl
# /opt/nomad/jobs/java-monolith.hcl
job "java-mono" {
  datacenters = ["edge-a"]
  type = "service"

  group "default" {
    count = 1
    
    network {
      port "app" {
        static = 8080
      }
    }

    task "tomcat" {
      driver = "exec"
      
      config {
        command = "/opt/nomad-java/bin/start.sh"
        args = []
        
        env {
          JAVA_HOME = "/usr/lib/jvm/java-17-openjdk"
        }
      }

      artifacts {
        source {
          type = "git"
          repo = "${var.git_repo}"
          dst_path = "/opt/nomad-java"
          trigger = null
        }
      }

      template {}
    }
  }
}
```

*Note:* We had to explicitly bind-mount the `/proc` and `/sys` filesystems inside the Nomad task for the Java app's metrics sidecar to work correctly. Docker/K3s handles this automatically via CRI, but Nomad `exec` driver does not; you must add `mount {}` blocks in your HCL if needed.

### 3. Shared Node Networking Tradeoff
This is where things get messy. K3s sets up a virtual interface (e.g., `cni0`) for Pod networking. Nomad also expects to assign IPs via its own CNI or IPAM plugin (we used the default IPAM with a DHCP server on the LAN).

**The Conflict:**
If both agents try to claim host IPs or set up bridge interfaces, you get routing loops. Our solution:
- K3s manages Pod IPs only.
- Nomad jobs run as `exec` tasks *without* CNI drivers initially, binding to loopback or shared host network for debugging. In production, we switched Nomad Java app to use the `process` driver with a specific IPAM plugin pointing to our existing subnet, bypassing K3s's CNI entirely.
- We disabled K3s's default bridge (`cni0`) creation for non-K8s pods by setting `CNI = false` in K3s config if we were using Nomad's native IP assignment. However, this broke egress filtering.

**Final Decision:** We kept K3s for CNI and let Nomad jobs use the host network namespace (`network_mode: "host"`) with explicit iptables rules injected via an init container to handle security groups. This avoids double NAT issues at the edge.

## Failure Modes and How We Recovered

### 1. Etcd Quorum Loss on Split Brain
Since we used a single K3s server etcd, losing that node (hardware failure) wiped all K8s state instantly. Nomad, however, persisted state to Consul which had its own redundancy via a separate peer group.
- **Mitigation:** We scripted an `etcdctl snapshot save` cron job on the K3s master every hour, storing snapshots to S3/minio. Recovery involves restoring to a fresh node and re-joining with `k3s server --etcd-snapshot ...`.

### 2. Nomad Agent Reboot During Job Placement
Nomad's client agent can crash if it runs out of memory or hits kernel OOM killer while reconciling jobs. This causes scheduled jobs to enter `failed` state repeatedly until the agent restarts, triggering a cascade of job restart loops.
- **Symptom:** High CPU spike on Nomad agent followed by rapid re-scheduling failures in Consul UI.
- **Fix:** We increased memory limits for the Nomad agent systemd unit and added `Restart=on-failure RestartSec=60` to prevent thundering herd restarts.

### 3. Network Namespace Leaks (CVE-2022-40827)
One of our edge nodes suffered a kernel vulnerability where Docker sockets were exposed. Since K3s uses containerd underneath, it inherited the socket path exposure risk if not patched immediately. Nomad's `exec` driver was safer here because it didn't rely on a socket file by default unless explicitly configured.
- **Lesson:** On bare metal edge devices, always pin kernel versions and patch within 24 hours. K3s updates are convenient but can introduce downtime; we scripted `rkt` or `k3s update --agent --server` with an air-gapped repo for critical patches.

## Honest Critique of the Architecture

This setup works, but it introduces operational complexity that contradicts the "edge simplicity" ethos.
1. **Duplicate State:** We now have two schedulers (K3s API etcd + Nomad Consul) holding state on the same disk. If `/var/lib` fills up during a K8s image pull spike, Nomad might fail to schedule, and vice versa. We solved this by separating `/var/lib/kubelet` and `/var/lib/nomad` into different LVM logical volumes.
2. **Upgrade Nightmare:** Upgrading K3s is one command. Upgrading Nomad requires stopping the agent, downloading new binaries, restarting. Doing both on a constrained edge cluster means you can't upgrade them independently without careful orchestration windows.
3. **Observation Fragmentation:** Prometheus queries K8s metrics via kube-state-metrics and Grafana dashboards. For Nomad jobs, we had to deploy Telegraf sidecars or use the Nomad Agent's built-in stats collector and scrape those endpoints separately. The observability stack is now "two worlds away."

## Final Verdict

For mixed workloads on bare metal edge devices where you need strict control over legacy binaries (Nomad) alongside containerized microservices (K3s), this hybrid approach is viable **if** you accept the operational overhead of managing two distinct scheduling planes.

If your goal is pure simplicity, stick to Nomad-only for everything (it handles static and dynamic workloads better) or Kubernetes-only with a Kustomize override layer for legacy apps. But if you have that Java monolith that simply won't containerize, this dual-stack pattern saves the day—provided you script your updates rigorously and separate storage volumes immediately.
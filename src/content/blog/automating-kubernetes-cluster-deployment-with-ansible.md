---
title: 'Bootstrapping a K8s Cluster with Ansible: The Playbook, the Pitfalls, and
  Why I Still Use It'
description: If you are reading this, you likely know that managing a bare-metal or
  VM-based Kubernetes cluster manually is a nightmare. You need to handle OS updates
pubDate: '2026-12-08'
author: Yash
tags:
- automating
- kubernetes
- cluster
- deployment
slug: automating-kubernetes-cluster-deployment-with-ansible
---

If you are reading this, you likely know that managing a bare-metal or VM-based Kubernetes cluster manually is a nightmare. You need to handle OS updates, kernel parameters, firewall rules, and `kubeadm` state across multiple nodes. Terraform is great for provisioning the hardware, but Ansible shines when you need to configure the actual operating system state on those instances before handing them off to `kubeadm`.

I have maintained self-hosted clusters for over five years. Here is the exact workflow I use to bootstrap a control-plane and worker node cluster using Ansible, along with the failure modes that will kill your deployment if you ignore them.

## Inventory and Grouping

Do not try to run everything in one monolithic playbook. Split it by role: `control`, `worker`, and `etcd` (often the same nodes).

```yaml
# inventory.ini
[control]
192.168.1.10 ansible_user=root ansible_become=yes
192.168.1.11 ansible_user=root ansible_become=yes

[worker]
192.168.1.12 ansible_user=root ansible_become=yes
192.168.1.13 ansible_user=root ansible_become=yes

[etcd]
192.168.1.10
192.168.1.11

[kubelet]
192.168.1.10
192.168.1.11
192.168.1.12
192.168.1.13
```

I use `ansible_become=yes` by default because Kubernetes requires root privileges for most system-level changes (mounting, systemd units, kernel params). If you are using a distro like Ubuntu 22.04 or RHEL 9, ensure your SSH keys have the correct permissions (`chmod 600 ~/.ssh/id_rsa.pub`).

## OS Hardening and Kernel Parameters

This is where most deployments fail silently. You cannot just run `kubeadm init` on a default VM. The kernel parameters must be set before `kubelet` starts, or it will panic.

Create a playbook task to handle this:

```yaml
- name: Set sysctl parameters for K8s
  ansible.builtin.sysctl:
    name: "{{ item }}"
    value: "{{ item.value }}"
    reload: true
  loop:
    - { name: "net.bridge.bridge-nf-call-ip6tables", value: "1" }
    - { name: "net.bridge.bridge-nf-call-iptables", value: "1" }
    - { name: "net.ipv4.ip_forward", value: "1" }
  register: sysctl_result

- name: Fail if reload failed
  ansible.builtin.fail:
    msg: "Failed to apply sysctl settings. Check /etc/sysctl.d/99-kubernetes.conf"
  when: not sysctl_result.changed and not sysctl_result.failed == false
```

**Critical Failure Mode:** `net.bridge.bridge-nf-call-iptables` must be 1 for CNI plugins like Calico or Flannel to work. If you skip this, your pods will get `NotReady` status immediately because IPTables rules won't match the pod network traffic.

## Swap and Memory Management

Kubernetes does not tolerate swap on nodes where the kubelet runs. If swap is enabled (common in cloud VMs with root disk over-provisioning), `kubelet` will fail to start, or pods will restart constantly.

```yaml
- name: Disable Swap
  ansible.builtin.shell: |
    swapoff -a
    sed -i '/.*swap.* /d' /etc/fstab
  args:
    creates: /proc/swaps
```

**Critique:** Using `shell` here is fine for this one-off task. If you were doing complex logic, I'd prefer the `ansible.builtin.lineinfile` module to edit `/etc/fstab`. However, `swapoff -a` is atomic enough for a bootstrap script.

## Control Plane Provisioning with kubeadm

This is the most dangerous part of the Ansible workflow. You cannot simply run `kubeadm init` inside an Ansible task without handling the state correctly. `kubeadm init` writes to `/etc/kubernetes/manifests`, creates network namespaces, and sets up etcd. If you run this on a node that already has a kubelet running, it will break.

I use a dedicated playbook for the control plane:

```yaml
- name: Install kubeadm components
  ansible.builtin.package:
    name:
      - kubectl
      - kubeadm
      - kubelet
      - containerd
      - cri-tools
    state: present

- name: Generate kubeadm token for workers
  command: kubeadm token create --print-join-command --token-ttl=24h
  register: join_command
```

**Tradeoff:** Generating the token inside Ansible is risky. If the control plane node crashes during the `kubeadm init` phase, you lose the CA cert and the token. I recommend running `kubeadm init` manually after the OS setup playbook finishes, or wrapping it in a transactional mount point (not supported by standard `shell` module).

Better approach: Use `ansible.builtin.command` to run `kubeadm init` but ensure you capture the output for token extraction.

```yaml
- name: Initialize Control Plane
  command: |
    kubeadm init \
      --pod-network-cidr=10.244.0.0/16 \
      --cri-socket=/run/containerd/containerd.sock \
      --upload-certs=true \
      --apiserver-advertise-address={{ ansible_default_ipv4.address }} \
      --v=5
  args:
    executable: /bin/bash
```

**Failure Mode:** `--upload-certs=true` is critical. If you set this to false, etcd encryption keys are not rotated on upgrade, and you cannot recover the cluster if a node fails. This is a hard requirement for production-grade clusters now.

## Worker Node Joining

Do not rely on static tokens in the playbook. Use `kubeadm join` with a dynamic token generated by the control plane task. However, Ansible cannot easily wait for the control plane to be fully ready before trying to join workers.

I recommend running the worker join command manually or using an Ansible task that retries the join if it fails due to network latency:

```yaml
- name: Join Worker Nodes
  command: "{{ join_command.stdout }}"
  loop: "{{ groups['worker'] | map('extract', 'ansible_hostname') }}"
  register: join_result
  until: join_result.rc == 0
  retries: 3
  delay: 10
```

**Reality Check:** Ansible is not ideal for orchestrating `kubeadm join` because it doesn't handle the network latency well. If your workers are on a slow network, they will time out waiting for the control plane certificate. I prefer generating the token once and distributing the join command via a simple script or Cloud Init user-data if using VMs.

## CNI Installation

After `kubeadm init`, you must install the CNI (Calico, Flannel, Cilium). Ansible can apply this manifest, but it requires the kubelet to be running and the API server to be reachable.

```yaml
- name: Apply Calico Manifest
  ansible.builtin.kubernetes.core.k8s_manifest:
    src: /tmp/calico.yaml
    state: present
    wait: true
  delegate_to: "{{ groups['control'][0] }}"
```

**Failure Mode:** If the CNI is not installed before pods schedule, every pod will fail with `NetworkNotReady`. Ansible tasks must run in a specific order: Control Plane -> API Server Up -> CNI Manifest -> Workers Join.

## Network Policies and Firewall Rules

You need to open ports for kubelet (10250), etcd (2379, 2380), and the API server (6443). Ansible can configure `firewalld` or `ufw`.

```yaml
- name: Open required ports on firewalld
  ansible.builtin.firewall:
    zone: public
    permanent: true
    state: present
    port:
      - "{{ item }}"
  loop:
    - "10250/tcp"
    - "6443/tcp"
    - "2379/tcp"
    - "2380/tcp"
```

**Critique:** Do not open `2379/2380` to the public internet. These are etcd ports. If you expose them, your cluster is vulnerable to unauthorized access. Use Ansible to restrict these rules to internal subnets only if possible.

## Honest Critique: Why This Approach?

I use Ansible for bootstrap because it handles OS drift better than Terraform does for stateful services like `kubelet`. Terraform destroys the node if you change an attribute in the `.tf` file, but Ansible updates the running state.

However, Ansible has significant downsides here:
1.  **State Management:** `kubeadm init` writes to `/etc/kubernetes/manifests`. If your Ansible playbook fails partway through, and you re-run it, `kubeadm reset` is required. Ansible does not track the state of a running cluster.
2.  **Performance:** Running `kubeadm join` inside an Ansible loop is slow compared to Cloud Init scripts that run on VM boot.
3.  **Complexity:** Managing etcd encryption keys and certificates via Ansible variables is error-prone. I recommend using `kubeadm init --upload-certs=true` as a hard requirement and never trying to manage certs manually in Ansible.

## Final Checklist Before Production

Before you commit this playbook to CI/CD, run these checks:
1.  Verify etcd disk space is at least 20GB free (default size is often too small for production).
2.  Ensure `crictl` and `containerd` are using the same runtime version across nodes.
3.  Run `kubectl get nodes -o wide` to verify worker join status before deploying workloads.

If you skip these steps, your cluster will be unstable at best and impossible to recover from a crash at worst. Ansible is a great tool for configuration management, but treat it as a setup script, not a state manager for the Kubernetes API.

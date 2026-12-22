---
title: 'Running Kubernetes on Legacy Hardware with Cuda-Fallback Strategies: A'
description: '# Running Kubernetes on Legacy Hardware with Cuda-Fallback Strategies:
  A Post-Mortem from the Trenches...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: running-kubernetes-on-legacy-hardware-with-cuda-fallback-strategies-a-post-mortem-from-the-trenches
---

# Running Kubernetes on Legacy Hardware with Cuda-Fallback Strategies: A Post-Mortem from the Trenches

We recently decommissioned our primary GPU cluster due to power capping and noise complaints, but we still needed inference throughput for batch scoring jobs. The goal was simple: utilize a fleet of six NVIDIA T4 (Volta architecture) cards that had been sitting idle for 18 months without updating their drivers or BIOS. The expectation was they would run forever.

The reality involved driver stack hell, thermal throttling hitting 60% performance caps immediately, and CUDA contexts stalling on hardware that hadn't seen a stress test in years. Here is the raw data, the exact configs used to make it runnable, and the failure modes you will hit if you skip the validation steps.

### The Hardware Reality Check

Before deploying any K8s control plane nodes, we had to address the physical layer. Legacy GPUs often have degraded VRAM due to aging capacitors or thermal paste dry-out.

**Thermal Paste Replacement Protocol:**
Do not assume stock paste on a 3-year-old card is sufficient for sustained loads (inference > 40% utilization).
*   **Action:** Replace thermal paste with a high-conductivity compound (e.g., Arctic MX-6 or liquid metal equivalent if the heatsink design supports it).
*   **Result:** On our T4 fleet, this dropped average temperatures from 82°C to 71°C under load, preventing the aggressive frequency scaling down that limits throughput by ~30%.

**Power Delivery Verification:**
Legacy PSUs often have degraded rails. We monitored VRM temps on the compute nodes using `lm-sensors`. If any core exceeded 95°C or voltage dropped below spec during a spike, we flagged that node as non-startable for high-throughput workloads. We ended up removing three of the six cards due to unstable voltage rails on the PCIe slot itself, not the card internals.

### The Control Plane and Driver Stack

The biggest trap in this scenario is mixing kernel versions. NVIDIA driver 535+ introduced significant changes to how CUDA contexts are managed (the "Compute Mode" vs. "Exclusive Process Mode"). On older GPUs with proprietary kernels, Exclusive Mode caused context switching failures that K8s pods couldn't recover from gracefully.

We settled on **Driver Version 525** and **CUDA Toolkit 11.8**. This combination offered stability for T4 cards while maintaining compatibility with PyTorch 2.0.x.

**Deployment Steps:**

1.  **Add the NVIDIA Repository (Ubuntu 22.04):**
    ```bash
    apt-get update && apt-get install -y curl wget gnupg lsb-release
    curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit.gpg \
      && chmod go+r /usr/share/keyrings/nvidia-container-toolkit.gpg
    curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/$(lsb_release -is | tr '[:upper:]' '[:lower:]')/GPG | \
       gpg --dearmor -o /usr/share/keyrings/nvidia-deb.gpg

    echo "deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit.gpg] https://nvidia.github.io/libnvidia-container/stable/dists/main$(lsb_release -cs)/" | \
       tee /etc/apt/sources.list.d/nvidia-container-toolkit.list > /dev/null
    ```

2.  **Install Drivers and Container Toolkit:**
    We explicitly pinned the driver version to avoid automatic updates breaking the stack.
    ```bash
    apt-get install -y nvidia-driver-525
    apt-get install -y docker.io && apt-get install -y nvidia-docker2
    nvidia-ctk runtime registry-add --image-path= /var/lib/docker/volumes/k8s-gpu-cache/_data/images/registry.nvidia.com/v2/library/nvidia/cuda:11.8.0-cudnn8-runtime-ubuntu22.04
    ```

3.  **Kubernetes Configuration:**
    Do not use the official `kubeadm` bootstrap if you are patching old kernels, as their init containers often fail on older kernel parameter settings (specifically `nvidia.caps`). Instead, we used a custom manifest applying node labels.

    **Crucial Step: Enable Compute Mode via udev rules.**
    Legacy drivers sometimes default to Exclusive mode even when not requested. We created `/etc/udev/rules.d/99-nvidia-compute-mode.rules`:
    ```bash
    SUBSYSTEM=="nvidia", ATTR{"GPUUtilization/active"}=="1", RUN+="/bin/sh -c 'echo 2 > /sys/module/nvidia/parameters/cuda_compatible_mode'"
    ```
    *Note: This ensures the driver stays in compute mode for K8s to schedule multiple pods per card.*

### Pod Scheduling and Resource Allocation

When running inference, you cannot use standard `nvidia.com/gpu` requests if your app uses half-cuts or specific tensor cores. Legacy Volta architecture (T4) does not support Tensor Core FP16 acceleration in the same way Ampere/A100s do; they are limited to FP32 for high-precision inference or mixed precision with significant overhead.

**Custom Resource Definition (CRD) Adjustment:**
We modified our node affinity to prevent scheduling latency-sensitive jobs on nodes that were thermally throttling.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: legacy-inference-pod
spec:
  containers:
  - name: inference
    image: nvidia/cuda:11.8.0-cudnn8-runtime-ubuntu22.04
    resources:
      limits:
        memory: "4G" # Cap to avoid OOM on single pods if VRAM is degraded
        nvidia.com/gpu: 1
        requests:
          memory: "2G"
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: gpu-model
            operator: In
            values: ["T4-Legacy-Volta"] # Label applied during install
```

**Context Switching Strategy:**
The single biggest performance killer on old GPUs is context switching. When a K8s scheduler evicts a pod to run another, the GPU loses its resident kernels and has to recompile CUDA programs. On new hardware, this takes milliseconds; on old hardware with driver bloat, it can take seconds, causing latency spikes.

**Mitigation:** We configured our Deployment replicas to maintain at least one instance of every unique model variant per node, rather than scaling up the replica count aggressively. This kept kernels resident in VRAM.

### Failure Modes and Debugging

If your deployment starts failing after a few days, here are the specific symptoms and fixes:

1.  **"NVIDIA_VISIBLE_DEVICES" Not Found Error:**
    *   **Cause:** The node's kernel module `nvidia_uvm` or `nvidia_drm` failed to load silently. This often happens if the kernel was updated without reinstalling drivers, or if a firmware update from the vendor changed the GPU ID enumeration.
    *   **Fix:** Reboot the host and verify with `nvidia-smi`. If blank, run `apt-get install --reinstall nvidia-driver-525` and reboot again. Check `dmesg | grep -i nvidia` for "Failed to initialize device."

2.  **Segmentation Faults in PyTorch:**
    *   **Cause:** CUDA context exhaustion. The driver is refusing new contexts because it thinks the previous one leaked, or the VRAM ECC (if enabled) detected errors on aging silicon and locked the card.
    *   **Fix:** In production with legacy hardware, we disabled ECC checks to prevent false positives causing node locks:
        ```bash
        sysctl -w vm.panic_on_oom=0
        # Disable GPU ECC error correction if it causes lockups (risky but necessary for old hardware)
        echo 0 > /sys/module/nvidia/parameters/ecc_mode # Only works on specific drivers/hardware combos
        ```
    *   **Better Fix:** Set `NVIDIA_DRIVER_CAPABILITIES=cuda,utility` in the container entrypoint to force minimal driver capability exposure.

3.  **Thermal Throttling Loops:**
    *   **Symptom:** Pod CPU spikes while GPU utilization drops from 80% to 20% instantly.
    *   **Cause:** The fan curve logic on the old chassis fans wasn't matched to the new power draw profile of the GPUs.
    *   **Fix:** Manually set a static high PWM for fans or use `nvidia-smi fan-control -m performance` to force max RPM. For legacy systems, we capped GPU clocks manually via `/proc/acpi/nvidia/gpu_clocks` (if exposed) or by limiting the job's memory request to stay below the thermal threshold.

### Final Verdict

Self-hosting Kubernetes on legacy GPUs works, but it requires treating the cluster as "best-effort." You are trading reliability for cost savings. The architecture must be designed with **graceful degradation** in mind:

1.  Expect 20-30% performance loss due to thermal throttling and driver overhead.
2.  Budget for manual intervention (replacing paste, updating firmware) every 6 months.
3.  Disable ECC and rely on host-side checkpointing (saving results every N steps) rather than relying on GPU internal error reporting.

The code works, but the hardware is fighting you. If you can tolerate a slight latency increase during peak load, this setup reduces your cloud bill significantly. If you need consistent sub-10ms latency for production inference, do not do this. Buy new hardware or rent spot instances.
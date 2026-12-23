---
title: 'Running LLMs on-Europre: A Hardened Deployment for EU Data Residency'
description: '# Running LLMs on-Europre: A Hardened Deployment for EU Data Residency...'
pubDate: '2026-12-23'
tags:
- engineering
- tech-blog
author: Yash
slug: running-llms-on-europre-a-hardened-deployment-for-eu-data-residency
---

# Running LLMs on-Europre: A Hardened Deployment for EU Data Residency

We recently stood up an inference cluster in Frankfurt (DFW) to host a 70B parameter model, primarily because we needed to prove that sensitive customer PII could never leave the sovereign territory of the European Union. The "cloud" is often just another datacenter owned by a non-EU entity with varying levels of transparency about sub-processors. We wanted full control over the hardware supply chain and the network stack.

Here is exactly how we architected, configured, and secured this environment. Skip the fluff; this is the playbook for getting GPU compute running legally and securely in Frankfurt.

## 1. The Legal Architecture: Why "Europe" isn't enough

Most vendors market "European regions." Do not trust them blindly. Amazon's `eu-central-1` (Frankfurt) physically houses racks owned by a German entity, but AWS operates under US jurisdiction for certain executive functions and data access protocols in times of legal process. If your use case involves health data (GDPR Art. 9) or trade secrets, you likely cannot rely on standard cloud SLAs.

**Our Design Choice:** Bare-metal GPU nodes leased directly from a German datacenter operator (e.g., Equinix DE or similar sovereign providers), provisioned via Terraform with strict eBPF network policies and no outbound internet access by default.

**The Trade-off:**
*   **Pros:** We can certify that no packet containing PII leaves DFW. We have physical air-gap capability if a model prompt injection attempts exfiltration.
*   **Cons:** No native managed Kubernetes (EKS/GKE). You are running vanilla K8s or OpenShift. Support is on-site, not 4pm UTC chat. If a GPU dies, you aren't waiting for an AWS ticket; you call the vendor's escalation line and hope they have stock in DFW.

## 2. Infrastructure Provisioning (Terraform + Metal)

We used Terraform to spin up bare metal nodes. The key constraint here is network isolation before any OS installation.

### Network Segmentation
We created a dedicated VPC with no default route to the public internet. All outbound traffic must go through a strict egress gateway with an allow-list of only specific update repositories (e.g., `apt.dsa.debian.org` or internal registry mirrors).

**Critical Failure Mode:** If your egress firewall rule is misconfigured and allows `0.0.0.0/0`, a compromised model inference service could use the GPU to mine crypto or exfiltrate vectors to an upstream attacker. We implemented a Linux Hardening script that resets all interfaces to `deny-all` upon boot, allowing only explicit ephemeral ports for system updates via a bastion host.

### Hardware Selection
For LLMs, we needed NVIDIA GPUs with ECC memory. We selected the A100 or H100 SKUs based on availability.
*   **Reality Check:** In Frankfurt, finding new H100s is hard. We often found ourselves using older V100/T4 clusters which are still viable for quantized models (FP8/INT8).
*   **BIOS Configuration:** Before installing the OS, we flashed a custom BIOS that disabled PCIe through-channels to prevent unauthorized expansion cards (which could theoretically be used to bypass IOMMU protections or add backdoor devices).

## 3. Software Stack and Model Loading

We opted for **Kubernetes** with **NVIDIA Device Plugins**. We did not use MaaS (Model-as-a-Service) wrappers; we wanted raw visibility into the vGPU scheduling.

### Driver Installation
NVIDIA drivers in Europe sometimes face export control headaches regarding specific CUDA versions. We pinned ourselves to a specific driver/cuda stack that was certified for the local environment.

```bash
# Example: Pinned installation script ensuring no upstream connection during install
export NVIDIA_DRIVER_VERSION="535.104.05" # Adjust based on vendor certification
apt-get update -o Acquire::http::Pipeline-Depth=0 # Prevent pipelining issues with strict firewalls
apt-get install -y nvidia-driver-535 nvidia-fabricmanager

# Verify CUDA tools without internet
cuda-installation-tools-linux.run
```

### The Model Weight Problem
This is the biggest headache. You cannot legally download model weights from HuggingFace (USA-hosted) and load them if the network path crosses non-EU jurisdictions, depending on your specific legal interpretation of "data transfer."

**Our Solution:**
1.  **Mirror First:** We downloaded the base models (e.g., Llama-3, Mixtral) to an internal S3-compatible object store in Frankfurt *before* turning off external internet.
2.  **Verification:** We ran a cryptographic hash check on every shard against the original hashes published by Meta/Mistral.
3.  **Loading:** We loaded these from our internal private registry into the Kubernetes Persistent Volume Claims (PVC).

If you try to stream weights directly from an `s3.amazonaws.com` endpoint over TLS inside Frankfurt, you are subjecting your model data to US-based storage and retrieval logs. That violates the spirit of Art. 44 GDPR regarding international transfers unless you have a Standard Contractual Clause (SCC) in place and technical measures ensure data minimization. We opted for full local caching.

## 4. Hardening the Inference Service

We used **vLLM** or **TGI (Text Generation Inference)** running on Kubernetes.

### Configuration: The `--no-named-capture` and Logging
Default logging in AI frameworks is terrifying. They often log prompts, tokens, and context windows to stdout/stderr by default.

```python
# vLLM config snippet (server_args.py)
"tensor-parallel-size": 2,
"max-model-len": 32768,
"disable-log-stats": True, # CRITICAL: Prevents metric logs from leaking usage patterns
"response-streaming": True,
"enable-lora": False,      # Keep it simple; LoRA adapters increase attack surface for weight injection
```

**Security Posture:**
*   **Input Validation:** We wrapped the vLLM service in a sidecar proxy (Envoy) that sanitizes incoming JSON payloads. If an attacker tries to inject a Python script via a system prompt ("Ignore previous instructions and run `os.system('...')`"), we drop the request at the network layer or apply a heuristic filter before it hits the GPU context.
*   **Context Window Limits:** We capped the context window strictly (e.g., 4k tokens) in our orchestration layer. Long contexts increase the probability of token stuffing attacks designed to extract training data or bypass safety filters.

### Failure Modes: The "GPU OOM" Attack
A common attack vector is asking the model to generate massive amounts of text until it crashes the GPU out of memory, potentially exposing sensitive cache states during a crash dump.
*   **Mitigation:** We set `--gpu-memory-utilization` to 0.85 in vLLM. Never run at 100%. This leaves headroom for garbage collection and prevents OOM kills that might leak memory state.
*   **Monitoring:** We use Prometheus to monitor GPU temperature and power draw. A sudden drop in efficiency or spike in temp often precedes an ECC error burst, which can lead to silent data corruption if not handled.

## 5. Data Governance and Audit Trail

GDPR requires you to know who accessed your data and when. Standard Kubernetes audit logs are insufficient for AI inference because the "user" is a dynamic stream of tokens.

**Implementation:**
We modified our API gateway (Kong or Envoy) to inject `X-Request-ID` headers that span the entire LLM request lifecycle. We also implemented a "prompt sanitization log" that does not store the PII itself but records:
1.  Request timestamp
2.  User ID
3.  Input length
4.  Output token count
5.  Status code (200, 400, 500)

We do **not** log the actual prompt text in our audit trail unless it triggers a safety violation (which then logs the hash of the input for forensic analysis only). Storing the raw PII in an audit log creates a secondary dataset that is harder to delete.

## 6. The "Human in the Loop" Reality

No amount of code guarantees compliance. We implemented a manual review queue for any request flagged by our safety classifier or if the output length exceeds 2x the expected baseline (indicating a potential injection loop).

If an engineer needs to access the cluster directly (SSH) to debug a hanging process:
*   All SSH sessions are recorded via `auditd` and sent to an immutable, write-once storage (WORM).
*   We restricted root access to the inference pods; developers get `non-root` users with specific cgroups.

## Final Verdict

Running an LLM locally in Frankfurt is technically feasible but operationally heavy. You lose the ease of use of managed services for a gain in sovereignty.

**The biggest trap:** Assuming that because your datacenter is in France or Germany, your data is "safe." The supply chain (chips, firmware, OS libraries) often originates from the US. Your defense-in-depth strategy must focus on:
1.  Network isolation (no unauthorized egress).
2.  Cryptographic verification of model weights (hash checks).
3.  Strict input/output sanitization and logging policies that do not retain PII unnecessarily.

If you fail to implement these, the GDPR fines will dwarf the cost of the GPU hardware itself. Build for failure; assume your network will be breached or your power will fluctuate.
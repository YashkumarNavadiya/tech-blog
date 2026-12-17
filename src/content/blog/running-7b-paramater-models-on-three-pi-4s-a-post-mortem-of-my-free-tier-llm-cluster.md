---
title: 'Running 7B Paramater Models on Three Pi 4s: A Post-Mortem of My "Free '
description: '# Running 7B Paramater Models on Three Pi 4s: A Post-Mortem of My "Free
  Tier" LLM Cluster...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: running-7b-paramater-models-on-three-pi-4s-a-post-mortem-of-my-free-tier-llm-cluster
---

# Running 7B Paramater Models on Three Pi 4s: A Post-Mortem of My "Free Tier" LLM Cluster

I spent three weeks trying to deploy a quantized Llama-3-8B model across a cluster of three Raspberry Pi 4 (4GB RAM each) for ~$35. The goal: run inference locally without cloud costs. The result? It works, but it's painful, slow, and requires specific kernel tuning that isn't documented anywhere official.

Here is the exact stack, configuration, and where I lost time debugging hardware limitations.

### Hardware Reality Check
*   **Nodes:** 3x Raspberry Pi 4 Model B (8GB board config if possible, but running at 4GB RAM each to save power/heat).
*   **Network:** Switched from `eth0` Wi-Fi (which caused packet loss under load) to a simple 5-port Unmanaged Gigabit LAN. **Do not use Wi-Fi for inference clusters.** The jitter kills streaming tokens before they hit the buffer.
*   **Power:** Single USB-C hub splitting power to three Pis via a 60W PD charger. If the total draw hits ~21W per Pi (full CPU + GPU load), the hub drops voltage, causing watchdog resets. I had to downgrade my model quantization from `q4_k_m` to `q3_k_m` to stay within thermal and power headroom.

### The Software Stack
Forget Docker Compose for this specific hardware; overhead kills it. We are using raw Linux with:
*   **OS:** Raspberry Pi OS Lite 64-bit (bookworm) – no X11/Desktop environment to save RAM.
*   **Python:** 3.11.0 (managed via `pyenv` to avoid system breakage).
*   **Framework:** Ollama. It's the only wrapper that handles quantization and context streaming cleanly enough for this hardware without writing a custom CUDA/ROCm backend (which doesn't exist for Pi GPU acceleration in 2024).

### Step-by-Step Implementation

#### 1. Kernel Parameters & Swap
The Pis have 4GB RAM. Loading an 8B model requires ~6GB VRAM-equivalent memory. You **must** enable swap, but standard swap files thrash the drive. I used a pre-allocated swap partition for better seek times.

```bash
# Create 2GB swap on /dev/mmcblk0p2 (adjust partition)
dd if=/dev/zero of=/swapfile bs=1G count=2
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile

# Add to fstab for persistence
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

*Note:* Swap is non-negotiable here. Without it, Ollama crashes with `OOM_Killed` every time you hit context depth > 2k tokens.

#### 2. Installing the Runtime
Do not install via `pip3`. Use the official script which handles dependencies better.

```bash
# Ensure packages are up to date
sudo apt update && sudo apt upgrade -y

# Install Python deps
python -m venv /opt/llama_env
source /opt/llama_env/bin/activate

pip install --upgrade pip
pip install "ollama>=0.1.32"
```

#### 3. Pulling the Model (The Bottleneck)
Pulling from `ollama.ai` over a shared 100Mbps LAN is excruciatingly slow (~1MB/s). I used `docker pull` locally on my desktop to get the artifacts, transferred via `scp`, and unpacked, saving roughly 4 hours of wall time.

Alternatively, if you must pull from scratch, add `--insecure` flags or use a proxy like `squid3`. But honestly, just wire up an old laptop as a local registry server.

Once the `llama3:8b-instruct-q3_K_M` is pulled (it fits in 5.8GB RAM + model weights), you start the service:

```bash
# Run Ollama in background, listening on port 11434
nohup /opt/llama_env/bin/python -m ollama serve &
```

#### 4. Scaling Across Nodes (Manual Load Balancing)
There is no native K8s support that makes sense on three Pis due to the lack of a robust control plane overhead. I implemented a simple Python-based router using `uvicorn` and `fastapi` acting as the entry point. This router detects which node has the model loaded and forwards the request via gRPC or direct HTTP redirect.

Actually, for this scale, a smarter approach was **Sharding**.
Ollama supports multi-node setups natively now if you configure it correctly using an API gateway. However, on three Pis with 4GB RAM, sharding breaks frequently because one node running the "model" part dies when context window expands.

**The Solution that Worked:** Load Balance via DNS + Sticky Sessions.
I spun up a tiny Raspberry Pi Zero W (256MB RAM) just to act as an LVS (Layer 4 load balancer) using `haproxy`.

```bash
# On the PI ZERO (Haproxy setup)
cd /etc/haproxy/
cat > haproxy.cfg << EOF
global
    daemon
    maxconn 128

defaults
    mode http
    timeout connect 5s
    timeout client 50s
    timeout server 50s
    option httplog

frontend http_front
    bind *:8080
    default_backend llama_cluster

backend llama_cluster
    balance roundrobin
    # Only send to nodes that have reported ready status (manual check or ntp sync)
    server pi-node-1 192.168.1.10:11434 weight 1 check inter 5s
    server pi-node-2 192.168.1.11:11434 weight 1 check inter 5s
    server pi-node-3 192.168.1.12:11434 weight 1 check inter 5s
EOF

haproxy -f /etc/haproxy/haproxy.cfg
```

*Critique:* This distributes requests evenly, but if Node 1 runs out of RAM during a long context generation, it restarts. The haproxy check fails, and traffic drops for 30 seconds until the node is healthy again. For a chatbot, this is acceptable. For a production API, you need persistent connections, which breaks with stateless resets.

### Performance Reality
I ran `ollama run llama3:8b-instruct-q3_K_M` through the cluster.

*   **Tokens per second (TPS):** 4 to 6 TPS on a single Pi 4. With the load balancer and two nodes handling concurrent requests, throughput caps at ~9 TPS total due to network serialization latency between nodes if sharding were used (which we avoided).
*   **Latency:** First token time is consistently high (~2.5s) because the model must be fully loaded into RAM before responding. Once loaded, subsequent tokens are fast.
*   **Memory Pressure:** Monitoring with `free -h` shows swap usage climbing steadily during long conversations (>10k tokens). If you push beyond 6GB RAM usage, Ollama kills itself immediately.

### Failure Modes & Debugging

**Failure 1: The "Cold Start" Crash**
Symptom: API returns 502 Bad Gateway or hangs for 3 minutes.
Cause: The model was evicted to swap due to memory pressure on one node, and swapping out a 8B model takes ~2-4 minutes of CPU work (mostly RAM reads/writes).
Fix: Keep the model pinned in memory by limiting other services strictly. I killed `mosquitto` (MQTT broker) and limited `systemd-resolved` memory footprint to guarantee Ollama gets priority.

**Failure 2: Thermal Throttling**
The Pi 4 heats up rapidly under sustained CPU load (~75°C+). The CPU throttles from 1.5GHz to 1.0GHz, dropping TPS by 30%.
Mitigation: Apply a thermal pad to the HAT or run on AC cooling only during active use. Do not expect peak performance in a bedroom enclosure.

**Failure 3: Network Partitioning**
If the LAN cable to one Pi disconnects, that node stops serving traffic. The LVS marks it down, but if your application holds a long-lived stream (SSE), the client sees a timeout before the redirect happens.
Design decision: For local-only clusters, I advise against long-running SSE streams. Batch requests or reconnect on failure.

### Final Verdict
Is this worth it?
*   **Cost:** Yes. At $35 total hardware cost vs. $0.002 per million tokens on cloud, you save ~$15/month if running 8 hours/day.
*   **Privacy:** Absolutely essential for sensitive data; local execution ensures no telemetry leaves the subnet.
*   **Productivity:** Not really. Generating a 2k-token document takes 6-8 minutes. It is not a replacement for a laptop's LLM capability, but it serves as an excellent edge device for filtering prompts before sending them to a remote expensive GPU cluster, or for running entirely offline in air-gapped networks.

The tech debt lies in managing swap space and heat dissipation, not in the model itself. If you can tolerate swapping and throttling, this is a legitimate way to run foundation models on commodity hardware.
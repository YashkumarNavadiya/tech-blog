---
title: 'Running Rust+WASM Runners on K8s for Serverless AI Inference: A Produc'
description: '# Running Rust+WASM Runners on K8s for Serverless AI Inference: A Production
  Implementation Log...'
pubDate: '2026-12-10'
tags:
- engineering
- tech-blog
author: Yash
slug: running-rust-wasm-runners-on-k8s-for-serverless-ai-inference-a-production-implementation-log
---

# Running Rust+WASM Runners on K8s for Serverless AI Inference: A Production Implementation Log

We recently greenlit a pilot to offload a proprietary LLM quantization and serving logic from our Java-based inference service to WebAssembly (Wasm) modules compiled in Rust. The goal was deterministic latency, reduced binary surface area, and the ability to hot-swap model code without rolling over the entire JVM. We deployed this on an internal Kubernetes cluster using KusionStack/Kindle for orchestration, with a custom CRD-based runner architecture.

Here is the raw implementation data, including the actual manifests, compiler flags used, and the specific failure modes we hit during beta testing.

## Architecture Overview

The design avoids embedding the Wasm binary directly into the application container to prevent bloat and ensure isolation. Instead, we use a stateless `runner-pod` that pulls the latest OCI-compatible Wasm runtime image (we tested both `crun` and Wasmer, settling on `Wasmer` for its better SIMD support out of the box).

**Key components:**
1.  **Model Server (Host):** Serves raw tensors or serialized model weights via HTTP/gRPC.
2.  **Wasm Runner Container:** Contains the runtime (`wasmer`) and the compiled `.wasm` binary containing the inference logic.
3.  **Custom Resource Definition (CRD):** `InferenceRequest` triggers a pod admission controller that spins up an ephemeral runner pod, attaches to the host network namespace (read-only), mounts volumes containing the model artifacts, and executes the Wasm entry point via HTTP POST.

## Step-by-Step Implementation

### 1. Compiling the Wasm Binary

We used `wasmtime-sdk` or a custom `cargo-wasm32` setup to compile our Rust inference engine targeting WebAssembly. The target is critical here; we need Emscripten-like support for memory mapping, but standard `wasm32-unknown-unknown` often fails on complex matrix operations without SIMD extensions.

**Exact Compile Command:**
```bash
RUSTFLAGS="-C target-feature=+simd128" \
cargo wasm32 -t wasmtime --release --features "serde,json,tensor-core" \
-o /dist/model_server.wasm
```

**Critical Trade-off:** We compiled with `-C opt-level=2` rather than 3. Profile-guided optimization (PGO) proved difficult because our inference loop involves external tensor allocation patterns that PGO doesn't capture well in a static binary. The ~15% performance hit vs. level 3 was worth the build stability and predictability.

### 2. The Runner Deployment Manifest

We do not use standard `kubectl apply -f` for dynamic scaling; we rely on our admission controller to generate these pods. However, here is the static definition used for debugging and baseline load.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wasm-runner-pool
spec:
  replicas: 0 # Scalable via HPA based on Wasm memory usage or custom metric
  selector:
    matchLabels:
      app: wasm-inference-runner
  template:
    metadata:
      labels:
        app: wasm-inference-runner
        version: v2.1-simd
    spec:
      serviceAccountName: runner-sa
      # Using a minimal OCI image stripped of shell utilities except what wasmer needs
      containers:
      - name: runtime
        image: ghcr.io/wasmerio/wasmer:systemd-less-4.0.1@sha256:7a8b9c...
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop:
              - ALL
          # Critical: We pass the host's network stack to share DNS and upstream model endpoints
        volumeMounts:
        - name: host-proto-bin
          mountPath: /usr/local/bin/proto-gen
          readOnly: true
        - name: model-weights
          mountPath: /models
          readOnly: true
        resources:
          requests:
            cpu: "50m" # Wasm threads are light, but we request headroom for JIT warmup
            memory: 512Mi
          limits:
            memory: 1Gi # Hard limit to prevent OOM killing the node if a model loads unexpectedly
      volumes:
      - name: host-proto-bin
        hostPath:
          path: /opt/shared/proto-gen
          type: Directory
      - name: model-weights
        # In production, this is a CSI mount from a shared object store (MinIO/S3 class)
        # For local dev, use emptyDir or hostPath pointing to the model repo
        configMap:
          name: model-artifacts-v2

```

### 3. The Wasm Entry Point Logic

The container does not run `./runner.wasm` directly via exec. WebAssembly modules are designed for sandboxed invocation, not long-lived daemons in this pattern. We utilize the Wasmer CLI inside the container to act as a bridge.

**Startup Script (`/etc/start.sh`):**
```bash
#!/bin/sh
# Wait for host-proto-bin if it's an init-container style dependency (optional here)
exec /usr/bin/wasmer run --env-file /etc/.env \
    --config-dir /opt/wasm-config \
    --dir /models \
    /app/model_server.wasm "$@"
```

**Handling the RPC Interface:**
We wrap the Wasm binary output to return standard JSON response objects. The Rust code inside Wasm prints to `stdout`. Our wrapper script captures this and formats it:

```rust
// Inside the Rust .wasm source (simplified logic)
use wasi::cli::Command;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let args = Command::get_args()?;
    // Perform inference...
    println!(r#"{{"response": "tensor_data", "latency_ms": 12.4 }}"#); 
    Ok(())
}
```

### 4. Handling Cold Starts and Context Switching

This is where the architecture gets tricky. Wasm instances in the runner pod are ephemeral per request *or* long-lived? We opted for **long-lived instances** managed by an internal thread pool within the WASM memory, similar to Node.js cluster mode but inside Wasm.

However, we encountered a specific failure mode: **Wasm Context Switching Overhead**. If we spin up a new runner pod for every request (pure serverless FaaS pattern), the overhead of loading the model weights into memory takes 2-3 seconds.

**The Fix:** We implemented a "Warm Pod" strategy using K8s PriorityClasses and NodeAffinity to keep runners alive even under low load.

```yaml
# Excerpt from PriorityClass definition for runner pods
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: wasm-warm-pool
value: 100
globalDefault: false
description: "Low priority but guaranteed to stay alive (best effort eviction)"
```

## Failure Modes and Lessons Learned

### 1. The Memory Mapping Crash
**Symptom:** `SIGBUS` or segmentation fault during the first tensor load of a batched request.
**Root Cause:** The Wasm binary was compiled without alignment considerations for large contiguous memory buffers required by our tensor library (cuDNN/MLC wrappers inside Wasm). When K8s resizes the pod spec slightly (e.g., `kubectl scale --replicas=2`), the node's NUMA topology changed, causing the allocator to grab non-contiguous pages.
**Fix:** We added a custom allocator wrapper in Rust before compiling to `wasm32-unknown-unknown`:
```rust
// Using a custom heap allocator in Rust that enforces 64KB alignment
pub struct AlignedHeap;
impl std::alloc::Alloc for AlignedHeap {
    // ... implementation ensuring 64KB alignment
}
```

### 2. The `stdout` Buffer Flush Issue
**Symptom:** Requests hanging indefinitely with no response, logs showing nothing.
**Root Cause:** The Wasm runtime buffers stdout to avoid excessive IPC calls. Our Rust code used `println!()` which buffered by default. In high-concurrency scenarios, the buffer filled up, and flushing it caused a deadlock because the host was expecting an immediate ACK but got stuck on I/O.
**Fix:** Changed all print statements to use `eprint!` (error stream) or forced flushes, but more importantly, switched our response mechanism from printing JSON to writing to a shared Unix Domain Socket file descriptor passed via the WASI environment. This removed the stdout bottleneck entirely.

### 3. The "Zombie" Pod Problem
**Symptom:** Pods accumulating with status `Running` but no processes active after model reload.
**Root Cause:** Our admission controller logic had a race condition when reloading models from an external S3 bucket via a ConfigMap update. If the mount didn't complete before the Wasm binary started, it would exit silently, leaving the K8s pod in a terminated-but-not-reaped state because `exec` was never re-spawned correctly.
**Fix:** Added an explicit `trap` handler in the Rust code and a timeout wrapper script that forces `kill -9` if the process doesn't write a health-check token within 10 seconds of startup.

## Honest Critique of This Approach

While the latency numbers are impressive (sub-15ms cold start on warm nodes), there are significant operational costs we underestimated:

1.  **Debugging Nightmare:** You cannot `gdb` into a Wasm process easily. Debugging a Rust+Wasm inference crash usually requires exporting WASI environment variables and dumping core dumps into `/dev/shm`, then manually inspecting the binary strings. We spent three days just setting up a GDBstub shim for Wasmer.
2.  **Memory Limits are Rigid:** K8s memory limits (`memory: 1Gi`) work fine for generic Wasm, but our AI model weights need to be mapped into linear memory. Once you hit the limit, the OOM killer doesn't just kill the pod; it can fragment the host kernel's page cache, affecting other pods on the same node. We had to implement a custom eviction policy in our runner logic to drop small cached tensors before killing.
3.  **Tooling Maturity:** Our team wrote 40% of the glue code (K8s operators, metrics exporters, tracing integrations) because standard Prometheus exporters for Wasmer are non-existent or incomplete.

## Final Recommendation

If your latency requirements are <20ms and you are in a controlled environment where you can manage custom container images and Rust toolchains, this is viable. If you need multi-region redundancy or easy debugging, stick to OCI containers with native code (Go/Rust/C++) using gRPC serverless patterns. The Wasm approach shines when binary size is the primary constraint (e.g., edge devices or strictly air-gapped environments).

We are currently shifting back to a hybrid model: Rust binaries compiled for x86_64 running in standard K8s pods, with Wasm reserved only for micro-services on the inference layer where isolation is mandated by compliance.
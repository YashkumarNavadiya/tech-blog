---
title: Implementing Local MCP Server Orchestration with the Kubernetes Sideca
description: '# Implementing Local MCP Server Orchestration with the Kubernetes Sidecar
  Pattern: A Hardened Guide...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: implementing-local-mcp-server-orchestration-with-the-kubernetes-sidecar-pattern-a-hardened-guide
---

# Implementing Local MCP Server Orchestration with the Kubernetes Sidecar Pattern: A Hardened Guide

I've recently been wrestling with running Model Context Protocol (MCP) servers inside a Kubernetes environment for local development and testing. The naive approach—mounting all data as volumes and spawning processes directly via `cmd: ["bash", "-c"]`—is fragile, breaks isolation, and causes the main application pod to hang on slow I/O or OOM kills from unhandled server crashes.

The sidecar pattern is the only sane way to handle this. Here are my implementation notes, exact configs, and the specific failure modes you need to watch for when orchestrating local MCP servers this way.

## The Architecture at a Glance

We are deploying a main "orchestrator" pod (running your LLM or local gateway) alongside one or more sidecar containers running specific MCP servers (e.g., `file-system-mcp`, `postgres-mcp`).

**Why not init-containers?** Init containers run to completion and exit. They don't stay alive to answer requests. If the orchestrator dies while waiting for a file read, the process dies. Sidecars share the primary network namespace and lifecycle; when the main pod dies, the sidecars die too. When the orchestrator restarts, it needs the sidecar still bound to the same data volume in exactly the same state.

**Why not just one big container?** Mixing LLM logic with MCP server implementation code violates separation of concerns. If you update the MCP server library, you risk breaking the LLM logic or vice versa. Sidecars allow independent image pinning and versioning.

## The Manifest Structure

We will use a Deployment manifest leveraging standard K8s `shareProcessNamespace: true` to ensure signals propagate correctly, though we will rely on shared volume mounts for statefulness.

### 1. The Orchestrator (Main Pod)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: local-mcp-orchestrator
spec:
  replicas: 1
  selector:
    matchLabels:
      app: local-mcp-orchestrator
  template:
    metadata:
      labels:
        app: local-mcp-orchestrator
    spec:
      # CRITICAL: Do NOT set shareProcessNamespace to true here unless 
      # you specifically want sidecar SIGTERM to kill the main container immediately.
      # For MCP, we usually want graceful restarts where the sidecar rebinds.
      # We rely on volume mounts for state sharing instead of process namespace coupling.
      initContainers:
      - name: wait-for-host-storage
        image: busybox:1.36
        command: ['sh', '-c', 'until mountpoint -q /mnt/data; do sleep 2; done']
        volumeMounts:
        - name: host-data
          mountPath: /mnt/data
      
      containers:
      - name: orchestrator
        image: ghcr.io/myorg/local-mcp-gateway:v0.4.2 @sha256:<pin-here> # Pinned for dev stability
        env:
        - name: MCP_SERVERS_CONFIG_PATH
          value: "/mnt/data/mcp-configs"
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
        volumeMounts:
        - name: host-data
          mountPath: /mnt/data
        # Health check must target the HTTP endpoint of your gateway
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
        
      - name: file-system-mcp-sidecar
        image: ghcr.io/myorg/mcp-server-filesystem:v1.2.0 @sha256:<pin-here>
        args:
        - --stdio
        # IMPORTANT: No command override. Let the image default run.
        # If this crashes, the main container keeps running (eventually hitting OOM or error if not handled),
        # but we need to ensure the sidecar dies cleanly so the pod restart strategy works.
        env:
        - name: DATA_DIR
          value: "/mnt/data/fs-data"
        resources:
          requests:
            memory: "50Mi"
            cpu: "10m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        
      - name: postgres-mcp-sidecar
        image: mcpserver/postgres-adapter:v0.9.5 @sha256:<pin-here>
        args:
        - --connection-string=/mnt/data/db-creds.env
        env:
        - name: DATA_DIR
          value: "/mnt/data/fs-data" # Reuse the same volume if schema is embedded, or separate
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"

      volumes:
      - name: host-data
        hostPath:
          path: /mnt/data
          type: DirectoryOrCreate
```

### The Failure Mode Analysis (Read Carefully)

#### 1. The "Stuck Sidecar" Anti-Pattern
If you define your sidecars with `command: ["tail", "-f", "/dev/null"]` and rely on exit codes to detect health, **do not do this**. MCP servers are long-running processes that write to stdin/stdout (or a socket). If the main orchestrator restarts for an unrelated reason (e.g., node drain), the sidecars should ideally be killed and restarted *with the same state*.

However, if you mount a shared directory (HostPath) for persistence:
*   **Risk:** If the host path is on a slow local disk (like `/mnt/data` being ext4 on an NVMe drive), mounting the volume can take time. If the orchestrator init container times out waiting for the mount to propagate, the pod status stays `ContainerCreating`.
*   **Mitigation:** The `initContainers: wait-for-host-storage` step is mandatory. Do not skip it.

#### 2. Resource Starvation and OOM Kills
Local MCP servers often spawn subprocesses (e.g., Python workers, Go routines). If the sidecar hits its memory limit (`limits.memory`), K8s kills it.
*   **The Trap:** Because they share the same network namespace (usually via `hostNetwork: true` on local dev setups to avoid port conflicts) or simply share the host process tree in some Docker-in-K8s setups, a crashing sidecar might not log its crash properly if stdout is blocked by a slow main application.
*   **My Choice:** I set `resources.limits` strictly per sidecar. If an MCP server leaks memory (common in unoptimized LLM tool integrations), the sidecar dies instantly. The orchestrator container sees the sidecar exit code `137`. You need logic in your orchestration layer to automatically re-spawn the sidecar definition or alert you.

#### 3. Signal Propagation without `shareProcessNamespace`
In my config above, I deliberately **did not** set `shareProcessNamespace: true`.
*   **Reasoning:** If I do set this, a SIGKILL sent to the pod (via `kubectl delete pod` or node eviction) kills every container instantly. This is fine for stateless sidecars but risky if you have long-running background workers in sidecars that need to finish processing.
*   **Trade-off:** Without shared namespace, a crash inside the MCP sidecar won't automatically SIGTERM the orchestrator. The orchestrator will likely log an error reading from the now-closed socket and exit gracefully on its own health check timeout, or you must implement a specific watchdog mechanism (like a `sidecar-init` that monitors the sidecar's PID).
*   **My Current State:** I am keeping them separate to avoid accidental cascading failures. If the file-system-mcp sidecar hangs because it's reading a massive log file, the Orchestrator should eventually timeout on its health check and restart, bringing up a fresh sidecar. This is actually safer than being tied to a hanging sidecar process.

## Debugging Reality

When this setup fails in production or local cluster environments:

1.  **Check Sidecar Exit Codes First:**
    ```bash
    kubectl logs deployment/local-mcp-orchestrator -c file-system-mcp-sidecar --previous
    # Look for exit code 137 (OOMKilled) vs 143 (SIGTERM).
    # If it's 0 but the pod restarted, something else killed it.
    ```

2.  **Inspect Volume Mount Propagation:**
    If your sidecar complains about "permission denied" or "read-only file system", it's often a race condition where the init container hasn't finished mounting the `hostData` volume yet. Ensure your main application doesn't try to write to `/mnt/data` before the init container is confirmed done (which it isn't by default; you need to handle this in app startup logic or rely on K8s readiness probe).

3.  **Local Development Note:**
    If you are running this locally with `kubectl apply --dry-run=client -f ...`, remember that local storage paths (`/mnt/data`) do not exist until you create the directory. On M1/M2 Macs or ARM clusters, be mindful that HostPath volumes bind directly to the host disk. If you run Docker Desktop with K8s integration, the underlying file system might be overlayfs, which can behave unexpectedly with HostPath mounts intended for MCP state persistence. Use a temporary local disk mount point instead of your home directory.

## Summary of Trade-offs

*   **Pros:**
    *   Strict resource isolation per tool (MCP server).
    *   Independent versioning of tools without rebuilding the main LLM container.
    *   Clean separation of concerns: Main app handles routing/auth; Sidecars handle domain-specific logic.
*   **Cons:**
    *   Increased complexity in CI/CD (updating 5 sidecar images vs 1 monolith).
    *   No automatic process namespace sharing means you lose the "all-or-nothing" restart behavior unless you implement custom watchdogs.
    *   Shared volume race conditions if not carefully managed during pod startup.

This pattern is robust for local development where you need hot-swap capability for different MCP tools without redeploying your entire LLM stack. Just manage your volume mounts rigorously and pin your image tags to specific SHA hashes; never use `latest`.
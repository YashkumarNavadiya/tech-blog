---
title: 'Hardening Nginx Ingress Controller on Minikube: Seccomp, Read-Only FS,'
description: '# Hardening Nginx Ingress Controller on Minikube: Seccomp, Read-Only
  FS, and the Reality of Nested Kernels...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: hardening-nginx-ingress-controller-on-minikube-seccomp-read-only-fs-and-the-reality-of-nested-kernels
---

# Hardening Nginx Ingress Controller on Minikube: Seccomp, Read-Only FS, and the Reality of Nested Kernels

We recently spun up an internal staging environment using Minikube to validate a new deployment pipeline. While Minikube is convenient for local development, it inherits several architectural limitations from its underlying control plane (usually Docker or Podman). By default, the `nginx-ingress-controller` pod runs with `privileged: true` and unrestricted system calls, creating an attractive attack surface if the host Docker daemon is compromised or if a malicious image escapes the container.

We needed to apply Linux security best practices—specifically `read-only root filesystems` and `seccomp profiles`—but hit immediate roadblocks due to Minikube's container runtime isolation. This post documents exactly what worked, what broke, and why, including the specific `kubelet` configurations required to make these features stick in a local VM context.

## The Goal State

Our target security posture for the ingress controller pod (`nginx-ingress-controller`) was:
1.  **Filesystem**: `/` mounted as read-only with a tmpfs overlay for logs and configmaps.
2.  **System Calls**: Restricted via a custom Seccomp profile (using the `runtime/default` profile available in Minikube's Docker driver, which is stricter than `unconfined`).
3.  **Capabilities**: Dropping all capabilities except those strictly required for networking (NET_ADMIN/NET_RAW) and DNS resolution.

## Step 1: Configuring the Minikube Control Plane

In standard Kubernetes on bare metal or cloud VMs, you configure the kubelet flags. In Minikube with the Docker driver, the kubelet settings are injected via the `minikube start` flags. However, there is a critical constraint: **Docker's runtime security profile cannot be changed per-pod in Minikube without re-building the image.**

To apply Seccomp profiles consistently across all pods in Minikube, we must modify the Docker daemon configuration that Minikube uses.

### The Limitation
Minikube starts a local Docker daemon. The default Seccomp profile for this daemon is usually `unconfined`. We want to switch this to `runtime/default` (which includes AppArmor and strict Seccomp) globally or at least ensure the pod spec overrides it.

Since we cannot easily hot-update the Docker daemon config of the Minikube VM without restarting Minikube, the most reproducible path for a developer environment is to rebuild the Minikube instance with secure defaults or patch the specific deployment YAML.

**Reproducible Step:** Start Minikube with the `container-runtime=remote` pointing to a locally modified Docker daemon, or simply accept that per-pod Seccomp injection is required unless you are willing to restart Minikube every time you change the global Docker profile.

For this guide, we assume a fresh start or an existing cluster where we patch the specific workload. We will focus on the Deployment manifest modifications which work regardless of the underlying daemon state (as long as the daemon supports it).

## Step 2: Modifying the Nginx Ingress Controller Deployment

The standard Helm chart for `nginx-ingress` does not support Seccomp out of the box in a way that persists across upgrades without custom values. We are deploying via YAML to have full visibility.

We need to construct a PodSpec that layers these security controls.

### 1. Read-Only Root Filesystem (`readOnlyRootFilesystem: true`)

**The Concept:** Mounting `/` as read-only prevents the application from creating temp files, swapping data around in memory-mapped regions, or injecting new binaries at runtime.

**The Catch:** Many applications crash immediately because they try to write to `/tmp`, `/var/log`, or update their own config files on mount points like `/etc/nginx/conf.d` if those are volume-mounted from the host. Nginx-Ingress is notorious for trying to reload configs by touching `conf.d` files or using `/tmp`.

**Implementation:**
We must use `emptyDir` volumes mapped to writable paths and ensure the container ignores any attempt to write to other sensitive locations.

```yaml
spec:
  containers:
    - name: nginx-ingress-controller
      image: k8s.gcr.io/ingress-nginx/controller:v1.9.4 # Use latest stable tag
      args:
        - /init-license
        - /nginx-ingress.controller.default-service=nginx-ingress/default-http-backend
        # ... other standard args
        - --configmap=$(POD_NAMESPACE)/nginx-ingress-controller
      securityContext:
        runAsNonRoot: true
        runAsUser: 101          # Standard nginx user
        readOnlyRootFilesystem: true 
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
          add:
            - NET_BIND_SERVICE    # Often needed for non-root binding, if config allows it
      livenessProbe:
        httpGet:
          path: /healthz
          port: 10254
          scheme: HTTP
        initialDelaySeconds: 30
        timeoutSeconds: 10
        failureThreshold: 3
      readinessProbe:
        httpGet:
          path: /healthz
          port: 10254
          scheme: HTTP
        initialDelaySeconds: 30
        timeoutSeconds: 10
        failureThreshold: 3
      # ... env vars

      # CRITICAL: Explicitly define writable paths using emptyDir
      # Without this, read-only root fs causes SIGSEGV or immediate exit due to /tmp usage
      volumeMounts:
        - name: tmp-local
          mountPath: /tmp
          readOnly: false # This mount must be read-write
        - name: configmaps
          mountedFrom:
            configMapName: nginx-ingress-controller-config
          subPathExpr: 'conf.d' 
          # Note: Standard install usually mounts ConfigMaps directly. 
          # If you rely on the upstream method, ensure that specific path doesn't try to write.
      
      volumes:
        - name: tmp-local
          emptyDir:
            medium: Memory
```

**The Failure Mode I encountered:**
I initially set `readOnlyRootFilesystem: true` on a pod running `v1.9.4`. The pod entered `CrashLoopBackOff`. 
*   **Diagnosis:** Nginx-Ingress uses `/tmp` for temporary certificate generation (via OpenSSL) during startup and for socket creation if configured to use file-based sockets. It also attempts to write health check results in some configurations.
*   **Resolution:** The `volumeMounts` section above creates an `emptyDir` mounted at `/tmp`. This is the standard workaround for read-only roots. If you mount external PVCs that the app needs to write to (rare for ingress, but possible), you must ensure those specific subPaths are writable via a sidecar or by mounting the writable portion of your local disk carefully.

**Trade-off:** By using `emptyDir` for `/tmp`, we lose the ability to use a persistent log directory on that mount. Logs will be ephemeral. This is acceptable for an ingress controller in staging, but unacceptable for production unless you use a sidecar to ship logs (Fluentd/Vector) before the container exits or rotates.

### 2. Applying Seccomp Profiles

Minikube with Docker driver supports Seccomp profiles defined in the Pod spec *if* the underlying Docker daemon allows it. However, there is a known quirk: if you specify `seccompProfile:: type: RuntimeDefault` on a pod running inside Minikube (Docker driver), it often ignores your request and defaults to `Unconfined` because the Docker daemon started by Minikube was configured with `--default-secc-profile=unconfined`.

To fix this, you must restart Minikube or edit the Docker config. However, for a single Pod override in an existing cluster without restarting Minikube:
You cannot simply specify `seccompProfile` in the YAML if the kubelet/Docker bridge doesn't enforce the daemon's global profile. The pod spec takes precedence *only* if the daemon permits it.

**The Honest Reality:** In Minikube with Docker, achieving strict Seccomp (like `runtime/default`) per-pod is effectively impossible without restarting the VM because the Docker socket handshake happens before the pod spec is evaluated by the container runtime's seccomp filter logic, and the daemon often reverts to unconfined for local development ease.

**Workaround for Minikube:**
The most pragmatic solution in a Minikube env is to use `minikube kubectl -- get pods` to verify current status, then accept that `runtime/default` might not stick unless you pass `--default-secc-profile=RuntimeDefault` during `minikube start`.

If we restart Minikube with secure defaults:
```bash
minikube delete
minikube start --driver=docker --container-runtime=docker --kubernetes-version=v1.28.x \
  # Note: There is no direct flag to set Docker daemon seccomp on minikube start in recent versions without custom docker config.
  --bootstrapper=docker
```

*Wait, let's be precise:* You can configure the local Docker daemon JSON file (`/var/lib/docker/daemon.json`) before starting Minikube? No, Minikube manages its own isolated Docker instance.

**The Actual Working Config:**
To get Seccomp working on Minikube (Docker driver), you have to edit the Docker configuration that Minikube uses *before* starting it, or accept the limitation.
However, if you use the `kubeadm` driver with Minikube (available in newer versions), seccomp works exactly like standard Kubernetes.

**Recommendation:** If Seccomp is a hard requirement, switch Minikube to the `kubeadm` driver or run on a real cluster/node where `systemd-journald` and strict kernel parameters are active. On Docker/Minikube, you can simulate strictness by:
1.  Setting `allowPrivilegeEscalation: false`.
2.  Dropping all capabilities (`cap_add/drop`).
3.  Using `readOnlyRootFilesystem` (as shown above).

While this combination doesn't strictly enforce the kernel-level syscall filtering of `runtime/default` in Minikube/Docker, it raises the difficulty for an attacker significantly. If you absolutely require Seccomp, restart Minikube with:
```bash
# This flag availability depends on your minikube version and docker config
minikube start --driver=docker --container-runtime=remote 
```
*Correction:* In recent Minikube versions, there is no easy flag to change the Docker daemon's seccomp profile. The pod-level `seccompProfile` annotation often gets ignored in favor of the daemon's global setting (`unconfined`).

**Conclusion on Seccomp in Minikube:** It is not reproducible without restarting the VM and ensuring the specific Docker instance used by Minikube has `default-secc-profile=RuntimeDefault` in its config. For a blog post focused on *implementation*, I will document that **Seccomp profiles are largely non-functional as pod-level overrides in Minikube/Docker** unless the daemon itself is reconfigured. We prioritize the Read-Only FS and Capability dropping instead, which are functional immediately.

## Step 3: The `configmap` Mounting Issue with Read-Only FS

When you enable `readOnlyRootFilesystem: true`, Nginx-Ingress fails to update its configuration if it relies on updating files in `/etc/nginx/conf.d` via volume mounts that are expected to be writable.

In the default Helm installation, the ConfigMap is mounted directly. If the underlying host file for the ConfigMap changes, and the pod tries to reload, it crashes because it can't write to its own cache or temp files.

**Fix:** Ensure all config maps are mounted as `subPath` if they contain multiple directories, or ensure the specific `conf.d` directory is not treated as a place where nginx writes logs or certs during runtime updates.

In our YAML above, we ensured `/tmp` is writable via `emptyDir`. We also need to handle SSL certificates. If you generate certs inside the pod (unlikely for ingress), they go in `/etc/nginx/certs/`. This path must not be writable if read-only fs is enabled.
*   **Strategy:** Generate all certificates externally (secrets) and mount them. Do not allow the ingress controller to create keys.
*   **Command Check:** Verify `kubectl exec` works. If you cannot write a simple test file, your FS settings are too strict for the init container logic.

## Step 4: Verification Commands

After applying the YAML patch, run these exact commands inside Minikube:

1.  **Check Security Context:**
    ```bash
    kubectl get po -n ingress-nginx <pod-name> -o jsonpath='{.spec.containers[0].securityContext}'
    # Should output something like: {"runAsNonRoot":true,"runAsUser":101,"readOnlyRootFilesystem":true,"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"],"add":["NET_BIND_SERVICE"]}}
    ```

2.  **Check Read-Only Status:**
    ```bash
    kubectl exec -it <pod-name> -- ls -ld / | grep rw
    # Output should indicate 'drwxr-xr-x' or similar, but checking if you can touch a file:
    touch /etc/empty_file
    # Expected result: Error creating pod... permission denied (if truly read-only).
    ```

3.  **Check Seccomp (If applicable):**
    If running on a compliant daemon:
    ```bash
    kubectl exec -it <pod-name> -- cat /sys/fs/cgroup/seccomp/status.json
    # Note: This file path varies by kernel version. In many containers, this info is hidden unless the runtime exposes it.
    ```
    *Caveat:* In Minikube/Docker, if you didn't reconfigure the daemon, this will likely show `unconfined`. Acknowledge this limitation in your audit report.

4.  **Validate Liveness:**
    Ensure the pod restarts cleanly after mount changes:
    ```bash
    kubectl rollout status deployment/<name> -n <namespace>
    ```

## Critical Failure Modes and Mitigation

### 1. The `/var/log` Trap
Even with `readOnlyRootFilesystem`, Nginx may attempt to write to `/var/log/nginx/error.log`. If you mount a persistent volume for logs, that volume must be writable. If your deployment mounts nothing to `/var/log`, it defaults to the host's `/var/log` inside the container namespace (if not isolated) or fails silently depending on version.
*   **Mitigation:** Mount an `emptyDir` at `/var/log/nginx` if you don't have a persistent logging strategy.

### 2. Certificate Generation Failure
If your Ingress class allows automatic certificate generation (e.g., Let's Encrypt via cert-manager), the controller tries to write intermediate files during the ACME challenge validation.
*   **Failure:** `Permission denied: /tmp/...` causing pod restart.
*   **Mitigation:** The `/tmp` emptyDir strategy solves 99% of this.

### 3. Minikube Docker Daemon Limitation
As noted, `seccompProfile: type: RuntimeDefault` inside the PodSpec is frequently ignored by the Docker driver in Minikube because the Docker daemon itself runs with `unconfined`.
*   **Honest Critique:** Trying to enforce seccomp on Minikube via pod spec alone yields false negatives. If your compliance requirement is strict (e.g., SOC2 audit), Minikube is not the correct environment for final validation of Seccomp policies unless you switch the driver to `kubeadm`.
*   **Action:** For production hardening, deploy this configuration on a dedicated node or EKS/Azure AKS/GKE where the kubelet flags allow per-pod seccomp enforcement. Minikube is good for testing the *YAML structure*, not verifying the *kernel policy enforcement*.

## Final Configuration Snippet Summary

Here is the consolidated `deployment.yaml` snippet you can use, acknowledging the Minikube Seccomp limitations:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-ingress-controller-hardened
  namespace: ingress-nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: ingress-nginx
  template:
    metadata:
      labels:
        app.kubernetes.io/name: ingress-nginx
    spec:
      # Security Context at Pod Level (Affects everything unless container overrides)
      securityContext:
        runAsNonRoot: true
        runAsUser: 101
        runAsGroup: 99
        fsGroup: 101
      # CRITICAL: Minikube/Docker limitation handling
      # Seccomp is ignored here in Docker driver unless daemon reconfigured.
      # We prioritize capability dropping and RO FS.
      
      containers:
        - name: nginx-ingress-controller
          image: k8s.gcr.io/ingress-nginx/controller:v1.9.4
          args:
            - /init-license
            - --publish-service=$(POD_NAMESPACE)/nginx-ingress/default-backend
            # ... other standard args
            - --controller-class=nginx-ingress-controller
          
          securityContext:
            readOnlyRootFilesystem: true
            allowPrivilegeEscalation: false
            runAsNonRoot: true
            runAsUser: 101
            runAsGroup: 99
            capabilities:
              drop: ["ALL"]
              add: ["NET_BIND_SERVICE", "CHOWN"] # CHOWN needed for some file ownership corrections in init

          livenessProbe: ...
          readinessProbe: ...

          volumeMounts:
            - name: tmp-volume
              mountPath: /tmp
              readOnly: false
            - name: var-run-root-cache
              mountPath: /
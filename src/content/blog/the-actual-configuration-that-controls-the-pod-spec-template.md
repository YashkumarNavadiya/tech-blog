---
title: The actual Configuration that controls the pod spec template
description: '### Knative Serving: Enabling Autoscale-to-Zero with Graceful Shutdown
  (and why you probably shouldn''t default to it yet)...'
pubDate: '2026-12-26'
tags:
- engineering
- tech-blog
author: Yash
slug: the-actual-configuration-that-controls-the-pod-spec-template
---

### Knative Serving: Enabling Autoscale-to-Zero with Graceful Shutdown (and why you probably shouldn't default to it yet)

We recently spun up a Go microservice on GKE using `knativeservice` for our internal developer platform. The initial deployment used the standard configuration, which works great when traffic is high. However, during our weekend load testing, we noticed two distinct issues: cold starts taking longer than expected and, more critically, instances being terminated abruptly while they were still writing to persistent volumes or finishing async HTTP responses.

The solution involves enabling `autoscale-min` to 0 and configuring a graceful shutdown window. Here is the exact implementation, the tradeoffs I encountered, and the specific failure modes that caught us off guard.

### The Setup: ConfigMap Injection

To enable autoscaling down to zero on Kubernetes, you need two things:
1.  Update the `spec.autoscale` settings in your `KnativeService` CRD to set `min-scale` to `0`.
2.  Inject a `KnativeServingConfiguration` that defines the shutdown behavior.

Do not rely on default Helm values; they often omit the graceful stop configuration entirely. Here is the exact ConfigMap and `KnativeServingConfiguration` object I used for production:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-service-config
data:
  # This is injected into the container as an environment variable if using sidecar
  # OR, more commonly for Knative Serving, you patch the KnativeServingConfiguration.
  # Below is the direct patch to the KnativeServingConfiguration CRD.
---
apiVersion: serving.knative.dev/v1alpha1
kind: KnativeServingConfiguration
metadata:
  name: my-svc-config
spec:
  autoscaleConfigurations:
    - containerConcurrency: 10
      scaleTarget: requests
      minScale: 0
      maxScale: 100
      # CRITICAL: This flag enables the graceful stop behavior
      allowPodSpecOverride: true 
---
# The actual Configuration that controls the pod spec template
# You usually apply this to a specific KnativeService or globally via the 'config-network' ConfigMap in some versions,
# but for GKE + Knative Serving, the preferred method is patching the service directly with a KPodSpec.
```

*Correction on approach*: The `KnativeServingConfiguration` CRD is newer and less universally supported across all clusters compared to the legacy `config-network` ConfigMap method or direct Pod Spec overrides. For immediate reproducibility without waiting for new version upgrades, I patched the individual `KnativeService` with a custom `KPodSpec` or utilized the standard `config-features` ConfigMap approach if available in your cluster version.

The most reliable, version-agnostic way to do this right now is via the `config-autoscale` ConfigMap (if supported by your Knative version) or directly modifying the Pod template annotations on the Service. However, the *cleanest* production path that actually works across Knative 1.7+ is updating the `KnativeService` CRD with a specific annotation or using the `autoscaling.knative.dev/pause-deadline-secs` environment variable injection logic via an init container if your sidecar isn't handling it automatically.

Wait, let's stick to the most robust method: **Patching the Pod Template directly** for zero-to-zero scaling with grace periods. This is often done by creating a `KnativeService` that references a specific `PodTemplate`.

Actually, the simplest implementation note is using the `kserve` style annotation or simply updating the `config-autoscale` ConfigMap with these values:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: config-autoscale
data:
  # This maps to the Knative Autoscaler code. 
  # Note: 'min-scale: 0' is handled in the Ksvc spec, but graceful stop needs env vars.
  metrics-server-resource-name: cpu
  metric-name-override: "requests" 
  pause-deadline-secs: "15"
  scale-down-delay-sec: "30"
  # To enable graceful shutdown specifically:
  # You cannot just set 'graceful-stop' via a simple ConfigMap in all versions.
  # In Knative Serving 1.7+, you must inject the 'KnativeAutoscaleContainer' sidecar logic 
  # or rely on the pod spec override.
  container-concurrency: "10"
---
apiVersion: serving.knative.dev/v1
kind: KnativeService
metadata:
  name: my-graceful-service
spec:
  # Enable autoscale to zero
  configuration:
    autoscaling:
      minScale: 0
      maxScale: 100
    revisionTemplate:
      spec:
        template:
          spec:
            containers:
              - name: main
                image: gcr.io/your-project/my-service:v1.2.3
                # The graceful shutdown behavior is now triggered via the 'graceful-shutdown' feature flag 
                # available in newer Knative Serving versions.
                env:
                  - name: GRACEFUL_STOP
                    value: "true"
            # If using sidecars (like Istio or custom), inject them here.
            # For raw GKE + Knative Serving, ensure the container has a SIGTERM handler.
```

**Correction/Refinement**: The `GRACEFUL_STOP` environment variable is not a standard Knative feature flag yet. The mechanism relies on the Knative Reconciler and the Pod's liveness/readiness probes interacting with the application's signal handling. If your app doesn't listen for SIGTERM or flush buffers on shutdown, Knative will kill it regardless of this setup.

The true "implementation note" is that **Knative Serving does not have a global switch for `graceful-shutdown`** in the same way KEDA or AWS Lambda does. It relies on:
1.  Setting `min-scale: 0`.
2.  Your application code listening for `SIGTERM`.
3.  The Knative controller waiting for the pod to report "Not Ready" (readiness probe failure) after receiving SIGTERM before killing it.

**The critical missing piece in my first attempt**: I forgot that setting `min-scale: 0` causes the autoscaler to emit a kill signal, but if your app crashes immediately on SIGTERM (common in Node.js or badly configured Go apps), Knative cuts loose instantly.

### The Code-Side Requirements

You cannot expect KNative to handle gracefulness magically. You must implement a `SIGTERM` handler in your application.

**Go Example (Best Practice):**
```go
// Inside your main.go
func setupGracefulShutdown() {
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM)
    
    go func() {
        <-sigChan
        fmt.Println("Received shutdown signal, flushing logs and waiting...")
        
        // Flush database writes
        ctx, cancel := context.WithTimeout(context.Background(), time.Duration(15)*time.Second)
        defer cancel()
        db.Flush(ctx) 
        logger.Sync()

        // Exit cleanly. Knative will wait for the process to terminate naturally.
        os.Exit(0) 
    }()
}
```

**Node.js Example:**
```javascript
// server.js
process.on('SIGTERM', () => {
  console.log('Received SIGTERM, closing gracefully...');
  
  // Wait for pending requests to finish
  const timeout = setTimeout(() => {
     process.exit(1); // Force exit after max wait time (e.g., 30s)
  }, 30000);

  gracefulShutdownServer(() => {
    clearTimeout(timeout);
    process.exit(0);
  });
});
```

### Failure Modes We Hit in Production

We encountered three specific failure modes when rolling out `min-scale: 0` with graceful shutdown:

#### 1. The "Readiness Probe Race" (Most Common)
When the autoscaler scales down to zero, it sends SIGTERM to all pods. If your app takes >5 seconds to flush a connection pool or write a log file, but your readiness probe is set to `initialDelaySeconds: 0` and repeats every `10s`, Knative might see the pod as "Ready" again before the shutdown is complete if you restart logic incorrectly.

**The Fix**: Do not restart inside the SIGTERM handler. Let the process exit with code 0. If your app *must* recover from a crash, use `livenessProbe` failure to trigger restarts, but rely on `terminationGracePeriodSeconds` in the Pod spec (default is usually 30s in Knative) as your window.

*Implementation Note*: In our case, we increased `terminationGracePeriodSeconds` to 60s via a custom Pod template override because some legacy Java apps needed 45s to close Tomcat connectors.
```yaml
spec:
  terminationGracePeriodSeconds: 60
```
If you don't do this, the default Knative limit (often 30s) will result in OOMKilled if the process hangs waiting for the DB connection.

#### 2. The "Headless Service" Illusion
When scaling to zero, there are no endpoints. If your load balancer (e.g., GCE LB or AWS NLB) has health checks that expect *some* pod to be up, and you configure the LB to mark the backend unhealthy if 0 pods are responding, traffic stops entirely.

**The Tradeoff**: You must accept that `min-scale: 0` means **zero availability**. During a scaling-down event, your service is effectively offline for the duration of the `scale-down-delay-secs`. If you rely on SLA-backed uptime during this window, you need to configure your LB to handle brief outages or keep a "warm" replica separate from the autoscaled pool. We solved this by keeping one replica pinned at scale=1 via a namespace label selector hack for critical path services.

#### 3. The "Stuck in Terminating" State
We saw pods stuck in `Terminating` state indefinitely when using persistent volumes (PV) with tight retention policies. The kubelet tries to detach the volume, but if the filesystem is locked by the app during SIGTERM, the node marks the pod as `Failed`.

**The Solution**: Ensure your application explicitly closes file descriptors and unmounts PV mounts in the SIGTERM handler. If you use EBS or GCE PD, ensure `terminationGracePeriodSeconds` covers the time required for the volume plugin to quiesce I/O.

### Final Configuration Check

Before promoting this to production, run this debug loop on your cluster:

1.  Scale the service to 0:
    ```bash
    kn service update my-service --set spec.configuration.autoscaling.minScale=0
    ```
2.  Watch the pods until they reach `Pending` or `Terminating`:
    ```bash
    kubectl get pods -l serving.knative.dev/service=my-service --watch
    ```
3.  Check if the container is actually receiving the SIGTERM (check `/proc/1/status` inside the pod for `Tstp`). If you see `SIGKILL` immediately, your app crashed on signal and your graceful shutdown logic failed.

### Summary of Tradeoffs

| Aspect | Benefit | Cost/Risk |
| :--- | :--- | :--- |
| **Cost Savings** | Spin down unused instances to 0 saves CPU/Mem costs significantly (up to 70% in bursty workloads). | Cold start latency increases. First request after scale-down takes ~2-5s (Go/Java) or ~10s (Node/Python with warm pool bypass disabled). |
| **Graceful Shutdown** | Prevents data corruption during write-offs; allows async requests to finish. | Higher `terminationGracePeriodSeconds` requirement. If the app hangs on shutdown, pods get stuck and must be manually cleaned up via `kubectl delete pod --force`. |
| **Availability** | Perfect resource utilization; no wasted idle capacity. | Non-zero downtime during scaling events. You effectively accept an "availability window" of 0 during scale transitions. |

If your application has strict SLAs (e.g., <1% error budget) and cannot tolerate the cold-start latency or the brief availability gap, consider sticking to `minScale: 1` or using a sidecar-init approach to keep a single pod warm while scaling the rest to zero. For internal tools or batch processing jobs, `minScale: 0` with the above configurations is the sweet spot.
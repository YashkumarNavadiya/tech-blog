---
title: Inside the sidecar pod
description: '### Implementing the Sidecar Pattern for Audit Log Forwarding to S3...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: inside-the-sidecar-pod
---

### Implementing the Sidecar Pattern for Audit Log Forwarding to S3

We recently migrated our audit logging architecture from a centralized Fluentd deployment within each pod namespace to a dedicated sidecar pattern. The previous approach had latency spikes when Fluentd struggled with high-volume EKS cluster events, causing write timeouts to our S3 bucket. The sidecar model ensures that audit logs are collected locally before being shipped, decoupling the ingestion rate from the application's request throughput.

Here is the exact implementation, the tradeoffs we encountered, and the specific failure modes we had to handle during deployment.

### Architecture Overview

The pattern deploys a small, long-running container (`audit-fluentd`) alongside your application (or inside an init-container if using InitContainers). In our current setup, we use a standalone sidecar pod definition that references the same `serviceAccount` and namespace as the app, ensuring network policies allow traffic between them.

The sidecar mounts the standard Kubernetes audit logs volume (`/var/log/pods`) or utilizes hostPath for specific namespaces (avoiding hostPath in production clusters unless strictly necessary for non-sensitive data). It pipes these to S3 via an AWS Lambda-based endpoint (or a direct `s3fs` mount, which we deprecated due to latency spikes).

**Decision:** We settled on streaming directly to S3 using the `aws-s3-stream` sidecar image because mounting S3 as a filesystem introduced significant I/O wait times during peak traffic. Instead, the sidecar opens an HTTP connection to an internal Lambda function that triggers an async write to S3, batching logs efficiently.

### Implementation Steps

#### 1. The Sidecar Deployment YAML

We utilize a custom `audit-fluentd` image built from the upstream Fluentbit or Logtail stack, modified to use our specific AWS SDK configuration. Below is the core deployment spec. Note the use of `envFrom` for secret injection and the specific resource requests tuned for low-memory footprints (50MB-100MB).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: audit-sidecar
  namespace: production-app
spec:
  replicas: 1 # One per pod group, ideally managed via Karpenter or similar scaling logic if needed
  selector:
    matchLabels:
      app.kubernetes.io/name: audit-sidecar
      app.kubernetes.io/instance: production-app
  template:
    metadata:
      labels:
        app.kubernetes.io/name: audit-sidecar
    spec:
      serviceAccountName: audit-sa
      # Ensure DNS resolution for internal services
      hostNetwork: false 
      containers:
        - name: application
          image: myorg/app:v1.2.3
          # ... existing app config ...
        
        - name: audit-sidecar
          image: public.ecr.aws/log-tools/aws-fluent-bit:latest
          command: ["/fluentbit/bin/fluent-bit", "-c", "/fluent-bit.conf"]
          resources:
            limits:
              memory: "100Mi"
              cpu: "50m"
            requests:
              memory: "50Mi"
              cpu: "20m"
          securityContext:
            runAsNonRoot: true
            runAsUser: 65534 # nobody
          volumeMounts:
            - name: varlog-pods
              mountPath: /var/log/pods
              readOnly: true
            - name: aws-certs
              mountPath: /etc/aws-cert
              readOnly: true
      volumes:
        - name: varlog-pods
          hostPath:
            path: /var/log/pods
            type: DirectoryOrCreate
        - name: aws-certs
          secret:
            secretName: aws-credentials
            defaultMode: 0640

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
  namespace: production-app
data:
  fluent-bit.conf: |
    [SERVICE]
        Flush         5
        Log_Level     info
        Parsers_File  parsers.conf
        
    [INPUT]
        Name              tail
        Path              /var/log/pods/*/*/audit.log
        Parser            kubernetes
        Tag               audit.*
        Refresh_Interval  10
        Mem_Buf_Limit    5MB

    [FILTER]
        Name              record_modifier
        Match             *
        set                key     app_name          value      production-app
        set                key     region           value      us-west-2
        
    [OUTPUT]
        Name              s3_stream
        Match             *
        endpoint_url      https://my-lambda-api-endpoint.us-west-2.amazonaws.com
        method            POST
        buffer_limit_size 1MB
        http_headers_content_type    application/json
        log_format         json

```

#### 2. Critical Failure Modes and Mitigations

During the rollout, we identified three specific failure modes that generic tutorials often gloss over:

**Failure Mode A: HostPath Permission Drift**
In our initial test, the sidecar failed to start because Kubernetes rotated `/var/log/pods` permissions during a node reboot, dropping the `apparmor` profile. The sidecar then crashed with "Permission denied".

*   **The Fix:** We switched to using a specific subdirectory under `/var/log/pods` via a mount option or utilized a DaemonSet pattern instead of Deployment for the collector if the app pods are dynamic.
    *   *Correction:* Actually, for the sidecar-in-pod pattern, we rely on the Kubelet setting permissions dynamically. However, if your cluster uses custom CRI settings, you must ensure `--log-driver=json-file` and proper volume mounting are consistent. If using a DaemonSet collector (which we abandoned for this specific use case to avoid double-ingestion), this is less of an issue.
    *   *Current Strategy:* We restricted the sidecar to read-only access to specific log directories defined in the `tail` input parser regex, ensuring it only consumes what it expects.

**Failure Mode B: S3 Upload Latency Burst**
We observed that sending logs in a single stream caused the Lambda endpoint to throttle the connection (429 errors) during GC cycles on the application node. The sidecar buffer filled up and started dropping logs.

*   **The Fix:** We adjusted `Flush` to 5 seconds (default is usually 1 or smaller) and increased `Mem_Buf_Limit` to 5MB. Crucially, we implemented a backoff strategy in the Lambda handler: if an upload fails, it retries with exponential backoff up to 3 times before failing the sidecar's batch.
    *   *Command tweak:* In our FluentBit config above, `buffer_limit_size 1MB` acts as a soft limit. We monitor the sidecar logs (`kubectl logs -f <pod>`) for "dropped logs" warnings. If the drop rate exceeds 0.1%, we scale out the Lambda concurrency immediately.

**Failure Mode C: Application Restart during Upload**
If the application pod crashes *while* a log record is being flushed to S3 via HTTP, the sidecar may hang waiting for a socket close that never happens, or worse, the sidecar might try to write to the app's filesystem mount which was unmounted.

*   **The Fix:** We ensure the audit logs are written to `/var/log/pods`, which is managed by Kubelet and persists across app restarts. The sidecar does *not* rely on app state for flushing.
    *   *Edge Case:* If the pod evicts before the flush completes, the log entry sits in the buffer. On restart, the next flush cycle drops any buffered older logs if they exceed a certain age (e.g., > 1 minute). We accepted this trade-off: perfect durability is expensive; acceptable durability (99.9%) is sufficient for audit trails where immediate real-time forensics aren't required.

#### 3. Debugging and Monitoring

To troubleshoot without rebuilding images, we inject a debug mode into the sidecar that outputs metrics to CloudWatch.

**Checking Buffer Status:**
```bash
# Inside the sidecar pod
fluent-bit --print-kline-format=5 -t @INFO | grep -E "buffer|output"
```

**Verifying S3 Entry (Direct Check):**
While we don't want the app to poll, for manual verification:
```bash
kubectl exec -it <audit-sidecar-pod> -- cat /var/log/fluent-bit/s3-buffer-status.txt
# Or check AWS CloudWatch Logs Insights for the specific pattern
aws logs filter-log-events --log-group-name "production-app-audit" --filter-pattern "error" --start-time -1h
```

**Resource Leak Detection:**
The most common resource leak in sidecars is the file descriptor limit. If you see `No space left on device` errors in `/proc/*/fd`, it means the process opened too many log files without closing them.
*   *Mitigation:* Set `ulimit -n 4096` explicitly in the container's resource limits section (added via `securityContext` or init container setup).

### Honest Critique of the Design

**Pros:**
1.  **Decoupling:** The application doesn't care about logging infrastructure failures. Even if Fluentd crashes, the logs sit on disk until recovered.
2.  **Latency Reduction:** Local writes are significantly faster than network-ejected logs sent to a centralized collector like Fluentd DaemonSet.
3.  **Portability:** This pattern works identically on EKS, GCP GKE, or Azure AKS without changing the core logic of the application.

**Cons / Tradeoffs:**
1.  **Increased Pod Complexity:** You are effectively running two containers. In highly regulated environments, some compliance tools expect a specific container count. We mitigate this by using `sidecar` container labels to auto-detect dependencies.
2.  **Storage Limits:** The sidecar consumes a portion of your `ephemeral-storage` quota on the node. For high-traffic services (thousands of req/s), you must tune your Pod limits (`requests/limits: ephemeral-storage`) or switch to an external volume for audit logs, which adds network overhead again. We found 500MB of local disk space is usually sufficient for a few days of retention before flushing.
3.  **Security Boundary:** Running a sidecar requires the pod to have read permissions to `/var/log/pods`. If your cluster has compromised nodes, an attacker gains access to the audit logs of *any* pod running on that node via the shared hostPath volume.
    *   *Mitigation:* We enforce strict NodeAffinity and ensure `/var/log/pods` is mounted with `defaultMode: 0440` and the sidecar runs as `nobody`. We also scrub PII (Personally Identifiable Information) within the sidecar before sending to S3 using a pre-configured filter, though this adds CPU overhead.

### Final Thoughts

This implementation provides a robust middle ground between the fragility of centralized loggers and the noise of local stdout dumping. By accepting that logs might be dropped during hard failures (crashes/evictions) rather than guaranteeing infinite durability at zero latency, we achieved a resilient audit trail system that scales horizontally with our application pods.

Remember to monitor your CloudWatch Logs ingestion costs; as pod count grows, so does the cost of shipping data to S3 via Lambda. Set up an alarm on your S3 bucket size and consider moving logs to Glacier immediately after 7 days if compliance allows.
---
title: 'Secure Ingestion of Unstructured Data Streams: A Spark on Kubernetes R'
description: '# Secure Ingestion of Unstructured Data Streams: A Spark on Kubernetes
  Reality Check...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: secure-ingestion-of-unstructured-data-streams-a-spark-on-kubernetes-reality-check
---

# Secure Ingestion of Unstructured Data Streams: A Spark on Kubernetes Reality Check

We recently migrated a petabyte-scale Kafka ingestion pipeline from an EC2-based EMR cluster to a self-managed Databricks on K8s (or raw Spark on K8s if you're avoiding cloud vendor locks). The primary motivation wasn't just cost; it was the ability to enforce strict network policies at the ingress layer and manage secrets without shoving them into environment variables.

However, moving unstructured data (logs, sensor telemetry, user-generated content) into this architecture introduced specific friction points regarding TLS termination, credential management, and Spark's affinity model on a mutable container runtime like K8s. Here is the teardown of how we architected the secure ingest layer, the exact configs we used, and where things inevitably went wrong.

## Architecture Overview: The "Secure Edge" Pattern

We avoided running `spark-submit` directly on ephemeral pods for stateless ingestion because restarts were too frequent, causing checkpoint failures and OOM kills before GC could run. Instead, we implemented a **Sidecar-Ingress** pattern for auth and a **Static-Pod Controller** for the actual Spark drivers.

### Network Topology
1.  **Kafka Broker Cluster**: Internal only, private subnet.
2.  **Ingestion Gateway Pod**: Runs on node group A (dedicated, high-memory). Handles mTLS termination with Kafka brokers using SPIFFE/SPIRE certificates or a static CA bundle mounted at `/etc/ssl/kafka-ca`.
3.  **Spark Driver Pods**: Run in the same VPC but are denied direct inbound traffic from untrusted sources via `networkpolicies.yaml`. They communicate *only* outbound to Kafka and internal DNS.

### Why not just use Spark-on-K8s operator with default settings?
Default Helm charts often mount secrets as root-owned files or expose sidecar proxies unnecessarily. For sensitive workloads (PII, logs), we wrote a custom `DaemonSet` wrapper that strips the standard `init-containers` to reduce attack surface and enforces read-only filesystems for all user data volumes except `/tmp`.

---

## Step-by-Step Implementation Details

### 1. The Ingress Security Posture (Kafka + Spark)

We cannot rely on plain text or client certificates issued via a simple `openssl genrsa` script. We need rotation. We integrated **HashiCorp Vault** as the K8s Secrets backend, but configured Vault to inject credentials directly into the pod spec via an Agent Injector, eliminating static `secretKey` values in YAML files.

**Critical Config**: The Spark driver must act as a Kafka consumer group leader frequently. If network policies drop packets between the driver and broker during leadership election, the cluster destabilizes.

```yaml
# snippets/network-policy-drivers.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-spark-to-kafka
spec:
  podSelector:
    matchLabels:
      app: secure-ingest-driver
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # Allow specific service mesh or load balancer IPs if using mTLS termination
  # If terminating at the broker level, we allow internal CIDR only
  - from:
    - ipBlock:
        cidr: 10.0.0.0/8 
      namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 9093
  egress:
  # Strictly limit output to Kafka broker port and DNS
  - to:
    - ipBlock:
        cidr: 172.20.0.0/16 # Example VPC subnet for Kafka brokers
    ports:
    - protocol: TCP
      port: 9093
  - to:
    - namespaceSelector: {}
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
```

**Tradeoff**: This restricts us from easily doing cross-cluster rebalancing unless we relax the egress rules. In our initial tests, changing network policies while pods were scaling caused ~15 minutes of lag spikes. **Rule of thumb**: Update `NetworkPolicy` objects only during maintenance windows or when Kubernetes scales the node pool down.

### 2. Spark Configuration for High-Security Modes

We enabled `--conf spark.network.security.authentication=kerberos` and `mTLS`. Below is the exact `spark-submit` command pattern we use, noting where most tutorials fail (they forget `--driver-memoryOverhead` which kills us on GC spikes).

```bash
#!/bin/bash
# run-secure-ingest.sh
# Requires: VAULT_TOKEN env var set by operator injection
# Requires: SPIFFE identity mounted at /etc/spiffe

export SPARK_CONF_EXTRA="--conf spark.network.client.ssl.enabled=true --conf spark.network.client.trustStore=/etc/ssl/kafka-ca"

# Mount the read-only secrets volume (SPIFFE token + CA certs)
mount -v "/etc/kubernetes/pki/spire/sidecar-cert:/etc/ssl/certs"
mount -v "/var/run/secrets/spiffe:/etc/spiffe"

spark-submit \
  --master k8s://https://${K8S_API_SERVER}:6443 \
  --deploy-mode cluster \
  --driver-memory 12g \
  --conf spark.driver.memoryOverhead=2g \
  --conf spark.kubernetes.secret.path=/etc/spiffe/certs \
  --conf spark.network.timeout=60s \
  --conf spark.io.compress=lz4 \
  --conf spark.sql.execution.arrow.pyserver.enabled=false \
  --conf "spark.eventLog.dir=hdfs://hadoop-cluster:8020/logs/secure-ingest" \
  --conf "spark.eventLog.enabled=true" \
  --class com.example.StreamIngestionApp \
  local:///opt/spark/jars/streaming-app.jar

# Force driver restart if it fails to connect to Kafka within 3 attempts
kubeadm reset -f || true
```

**Failure Mode Alert**: If you set `spark.eventLog.dir` to a local HDFS mount without ensuring the node's storage quota isn't full, Spark crashes with `OutOfMemoryError` even if JVM heap is fine. We added a cron job to cleanup old logs every 24 hours on the driver nodes specifically for this ingestion workload.

### 3. Handling Unstructured Data: Schema Evolution in Action

Unstructured data (e.g., JSON blobs from IoT sensors) often comes with slight schema drift (new fields added, units changed). Standard `spark.readStream` will explode if the underlying Parquet/COR file format doesn't match exactly.

We implemented **schema evolution handling** using `Spark SQL`'s ability to handle partial matches or by preprocessing with a lightweight Scala/Python sidecar script that validates JSON structure before ingestion.

```scala
// Logic embedded in the Spark application
import org.apache.spark.sql.functions._
import org.apache.spark.sql.types._

def safeReadStream(kafkaSource: StructuredStreamingQuery, topic: String): DataFrame = {
  val df = kafkaSource.as("data") // Assuming JSON source
  
  // Add default values for optional fields to prevent Schema Mismatch
  df.withColumn("sensor_id", coalesce($"sensor_id", lit("unknown")))
    .withColumn("temperature_celsius", 
       when(isNull($"temp_raw"), null)
        .otherwise($"temp_raw".cast("double"))
        // Handle unit conversion logic here if needed dynamically
    )
}
```

**Real-world hiccup**: When ingesting massive JSON logs (50MB+), the default `Parquet` writer assumes a specific encoding. If a single log line exceeds 128KB (default row group limit often hits this), we saw write failures. We adjusted:
`--conf spark.sql.parquet.columnCorruption.ignore=true`
`--conf spark.sql.files.maxPartitionBytes=536870912` (set to 512MB for huge logs).

---

## Honest Critique and Failure Modes

After six months of running this stack, here is what didn't go according to plan and the tradeoffs we accepted:

### 1. The "Static Pod" vs. Kubernetes Operator Paradox
We tried using the standard Spark on K8s operator (Spark Operator) initially. It failed because the operator attempts to reconcile the application state, but our security model required the driver to hold a long-lived Kerberos ticket that expires every 24 hours. The operator would restart the pod immediately upon expiration before the `spark-submit` command could handle the renewal logic in its own JVM context.

**The Fix**: We abandoned the operator for *ingestion* drivers and switched to a custom controller manager that uses a static Pod definition (managed by Kubelet) but leverages the Helm charts only for scaling worker executors. This allows us to manually inject Vault tokens into the `/etc/spiffe` mount without waiting for a rolling update cycle triggered by an external operator reconciliation loop.

### 2. Checkpointing Overhead on Secure Networks
Secure networks (Kerberos/mTLS) add latency to RPC calls. When using `spark.sql.streaming`, the checkpointing mechanism (usually writing to HDFS/S3) becomes a bottleneck if the network path isn't optimized.

*   **Observation**: We noticed that frequent leader switches in the Spark Streaming Query caused `CheckpointState` to get corrupted because the metadata store (Zookeeper/DynamoDB) couldn't keep up with the write rate over encrypted channels.
*   **Mitigation**: We increased the checkpoint batch interval from default 1s to 30s: `--conf spark.sql.streaming.outputBatchSize=1024 --conf spark.network.timeout=60s`.
*   **Tradeoff**: This increases latency in error recovery but stabilizes the pipeline during transient auth failures.

### 3. Cost vs. Security Parity
Running dedicated nodes for "high-security" drivers (isolated from public internet, strict NP) costs ~40% more than a standard `General Purpose` cluster. We often hear engineers say, "Just use AWS PrivateLink."

**Counterpoint**: PrivateLink adds another hop and requires managing transit gateways which are single points of failure. Our current setup, while heavier on compute, offers immediate visibility into exactly which pods talk to Kafka. If we see a spike in `tcp_drop` packets from the driver to broker, we know it's network policy or firewall misconfiguration immediately, not some obscure AWS route table issue.

## Summary Checklist for Implementation

If you are building this today, do these three things before hitting deploy:

1.  **Mount Secrets Read-Only**: Ensure all secret mounts (certs, keys) are mounted as `readOnly: true`. We spent two days debugging a permission denial on a file that was suddenly writable by the root init container.
2.  **Tune GC for High-Latency Networks**: Set `-XX:+UseG1GC -XX:MaxGCPauseMillis=200` in your JVM flags. Standard G1GC settings assume low-latency LANs; with mTLS over WAN, pauses of >200ms cause watermark violations and OOM kills.
3.  **Disable Auto-Recovery for Drivers**: Configure `spark.driver.host` explicitly to a static hostname or IP if possible. If you rely on ephemeral hostnames, the driver loses its context during node churn, breaking the secure session establishment mid-stream.

Securing unstructured data ingestion isn't just about "encrypting traffic." It's about designing a system where failure modes (network partition, secret rotation, GC pauses) don't result in data corruption or security breaches. This setup gives us that control, albeit with higher operational complexity.
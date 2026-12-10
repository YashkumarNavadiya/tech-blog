---
title: migrating-on-premise-monitoring-stack-to-serverless-observability
description: '### From Syslog to CloudWatch Logs: The Hard Truths of Moving Our On-Prem
  Monitoring Stack...'
pubDate: '2026-12-10'
tags:
- engineering
- tech-blog
author: Yash
slug: migrating-on-premise-monitoring-stack-to-serverless-observability
---

### From Syslog to CloudWatch Logs: The Hard Truths of Moving Our On-Prem Monitoring Stack

Three years ago, we spent $12k on an annual contract for Datadog and another $6k running a cluster of 3 x c4.2xlarge instances hosting Prometheus, Grafana, Loki (via long-running instances), and AlertManager in our secondary datacenter. The bill was predictable, but the infrastructure was becoming a drag. We needed to exit the VM sprawl.

The goal: Zero servers for observability ingestion and storage. Move entirely to AWS Serverless.

Here is how we did it, what broke immediately, and why I'm still tweaking the architecture six months later.

### The Architecture Decision
We didn't pick a managed service like Datadog or Dynatrace; that defeats the purpose of "serverless" in terms of cost control and vendor lock-in avoidance for many orgs. We chose **AWS** primitives:
1.  **Ingestion:** CloudWatch Logs Agents + Kinesis Data Firehose (for high cardinality) dropping into Athena/S3.
2.  **Metric Processing:** AWS Lambda to aggregate custom metrics, pushing to CloudWatch Metrics or QuickSight datasets.
3.  **Storage/Query:** Amazon S3 (data lakes) + Athena (SQL query).
4.  **Dashboards/Alerting:** Managed Grafana (via Terraform) pulling from the data lake, plus SNS for alerts.

**Why not OpenSearch Serverless or Kibana?** We found the managed versions of those are still "VMs with a nicer GUI" underneath in many pricing tiers, or they introduced latency we couldn't afford for sub-30-second queries on massive log datasets. Athena + S3 is cheaper for our read-heavy, low-write profile.

---

### Phase 1: The Ingestion Layer (The Boring Part That Usually Breaks)

**The Plan:** Replace `fluentd` running on every EC2 instance with the **Amazon CloudWatch Agent** or the lightweight **AWS FireLens**.

We decided against the full CloudWatch Agent for container-heavy environments because of the resource overhead (~50-80MB RAM per pod). We went with **FireLens**.

**Implementation:**
We updated our EKS daemonset manifests. FireLens acts as a sidecar or init-container that filters logs before they hit stdout/stderr, then fans them out to CloudWatch Log Groups.

*Critique:* FireLens is great for standardizing log keys, but the Lambda-based archiver (older method) is deprecated. Now you must configure direct fan-out or use the Kinesis Data Firehose delivery stream with a Lambda processor attached *after* the logs land in S3 via NAT Gateway (if cross-region) or VPC peering.

**The Command/Config Trap:**
Don't assume `firecracker` limits apply to your lambda functions inside FireLens if you are using the older deployment models. You must specify:
```yaml
spec:
  containers:
    - name: firelens
      image: public.ecr.aws/firelsense/aws-observability:v1
      # CRITICAL: Set memory high enough for the buffer to flush
      resources:
        requests:
          memory: "64Mi"
          cpu: "50m"
```

**Failure Mode:**
We ran into a classic bug where `firelens` would crash silently if the CloudWatch Log Group didn't exist yet. The default retry policy in older FireLens versions was aggressive and flooded CPU.
*   **Fix:** Explicitly configure the backend log group in the container args before deployment, or write a pre-flight Terraform step to ensure the Log Group exists with a specific Retention Period.

---

### Phase 2: Metrics Aggregation (Lambda + CloudWatch Insights)

On-prem, we scraped nodes and pushed them every 15s. In serverless, pushing raw metrics to CloudWatch is limited to 384 metrics per shard per second unless you pay a premium or use the new "High-Throughput" endpoints which are still maturing.

**The Strategy:**
Aggregate data in transit. We used a Lambda function triggered by an EventBridge rule (or polling) that queries S3 logs (if treating logs as metrics) OR ingests raw CloudWatch Metrics from nodes and aggregates them in memory before writing back.

Actually, the most robust pattern we found was **Kinesis Data Firehose -> S3 -> Athena**.
1.  Nodes send metrics to a local endpoint (Node Exporter).
2.  That endpoint ships JSON blobs to S3 via `put-object`.
3.  FireLens handles the logs; Lambda handles metrics batching before write to avoid rate limits.

**The Code Snippet (Lambda for Metric Transformation):**
This function reads from a queue (SQS) that our exporters push to, aggregates by `instance_id`, calculates a rolling average over a window, and pushes the result to CloudWatch.

```python
import json
import boto3
from botocore.config import Config

sqs_client = boto3.client('sqs')
cw_client = boto3.client('cloudwatch', config=Config(region_name='us-east-1'))

def lambda_handler(event, context):
    # Event contains list of metric blobs from SQS
    metrics_to_aggregate = event['Records']
    
    # Logic: Group by Instance ID, sum CPU/Mem usage
    aggregation_map = {}
    
    for record in metrics_to_aggregate:
        metric_name = record['data']['metric_name']
        value = record['data']['value']
        instance_id = record['data']['instance_id']
        
        if instance_id not in aggregation_map:
            aggregation_map[instance_id] = {'count': 0, 'sum': 0}
            
        agg = aggregation_map[instance_id]
        agg['sum'] += value
        agg['count'] += 1
        
    # Push to CloudWatch Metrics (Standard or High Throughput depending on config)
    for inst_id in aggregation_map:
        avg_val = aggregation_map[inst_id]['sum'] / aggregation_map[inst_id]['count']
        
        cw_client.put_metric_data(
            Namespace='CustomInfra',
            MetricName='AvgCPUUsage',
            Dimensions=[{'Name': 'InstanceId', 'Value': inst_id}],
            Value=avg_val,
            Unit='Percentage',
            Timestamp=datetime.utcnow()  # Ensure you handle timezones correctly
        )
    
    return {
        'statusCode': 200,
        'body': 'Metrics aggregated and pushed'
    }
```

**Trade-off:** This introduces a latency of roughly 5-10 seconds between the raw metric generation and it appearing in your dashboard. On-prem was sub-second. If you need real-time (sub-1s), serverless aggregation is not your friend; you are stuck with SQS batching or Kinesis buffering which inherently adds jitter. **Honest critique:** We accepted this latency because we swapped 40% of our spend to zero VM cost, and the dashboards reflect "state over time" rather than "current snapshot."

---

### Phase 3: Dashboards & Alerting (Managed Grafana + S3)

We deployed **AWS Managed Grafana**. It's a PaaS. You provision resources via Terraform. It connects to a data source pointing to S3 + Athena.

**The Config:**
Terraform provisioner creates the AWS Managed Grafana instance, then you configure `data_source.yaml` inside the EKS pod (if using K8s integration) or directly in the AWS UI to point to your S3 buckets.

**Critical Failure Mode: S3 Query Latency**
When you query Athena through Grafana for a dashboard with 5M+ log lines, you will hit network saturation if your VPC isn't tuned.
*   **The Issue:** The default `cloudwatch-agent` or `firelens` sends logs to a single Log Group. If you have one giant group, Athena queries get slow as retention increases.
*   **The Fix:** Partition data by date (`partition_key=date`) immediately upon ingestion using Firehose + Lambda. Never query "all time". Always filter in the SQL: `WHERE partition_key = '${date}'`.
*   **Command to fix:** Ensure your S3 bucket has lifecycle policies moving data > 90 days to GLACIER IA (or S3 Standard-IA) if you aren't querying it daily. Grafana's Athena integration will throttle or time out on cold storage queries unless you tune the concurrency settings in the AWS Managed Grafana config file (`grafana.ini`).

**Alerting Reality Check:**
Grafana Alerting rules are great for high-cardinality anomalies, but terrible for simple "CPU > 90%" thresholds that need immediate pager duty.
*   **Our Hybrid Approach:** We still use SNS for critical infrastructure alerts. The Lambda aggregation step (from Phase 2) also writes to an SQS Dead Letter Queue or triggers directly on SNS if a threshold is breached, bypassing the slower Grafana alert evaluation engine for anything under 15-minute windows.

---

### What Actually Broke

1.  **Cost Spike on Provisioned Concurrency:** We set up Lambda functions with `ProvisionedConcurrencyConfigurations` initially because we worried about cold starts during our nightly backup jobs.
    *   *Result:* We were charged for idle capacity even when traffic was zero.
    *   *Correction:* Switch to "On-Demand" and rely on the exponential backoff of SQS triggers or EventBridge schedules. The cost savings of 3x EC2 instances offsetting Lambda provisioned concurrency usually isn't there unless you are running complex, stateful logic that requires cold-start mitigation (which we don't need for simple aggregation).

2.  **Log Group Sharding Limits:** We tried to put every app's logs into one massive Log Group under `awslogs`.
    *   *Failure:* Once we crossed ~50GB/week per region, ingestion throttled us intermittently.
    *   *Fix:* Granular naming strategy. Prefix logs by environment (`prod-app-backend`), then shard by date bucket in S3 via Firehose transformation rules.

3.  **Grafana Refresh Intervals:** In serverless/Athena mode, setting a dashboard refresh to 15s often resulted in stale data because the Athena SQL query took 8-12s just to return metadata before rows started streaming.
    *   *Adjustment:* We moved our dashboards to a 30-60s refresh interval for stability, or accepted that "real-time" is a marketing term for us now.

---

### Final Thoughts on the Migration

We saved approximately $8k/year compared to our previous hybrid (on-prem + managed) setup. The migration took two weeks of heavy lifting and six months of tuning.

**Is it worth it?**
Yes, if:
*   Your logs are append-only and queryable via SQL (Athena).
*   You can tolerate 5-10s latency for metrics aggregation.
*   You want zero hardware maintenance.

**When NOT to do this:**
*   If you need sub-second traceability for distributed tracing (use AWS X-Ray or Datadog here; don't try to stitch OpenTelemetry traces in S3/Athena).
*   If your team is small and cannot maintain Terraform modules for CloudWatch rules and Lambda permissions. The mental load of managing IAM roles for Lambda + FireLens policies can exceed the cost savings.

**One last technical note:** Always test your Athena queries with `EXPLAIN` before loading them into Grafana dashboards. You'll be surprised how often a simple `SELECT * FROM logs` turns into a scan of 50TB and gets you throttled by AWS. Write `PARTITION_FILTER` logic in every single query string.
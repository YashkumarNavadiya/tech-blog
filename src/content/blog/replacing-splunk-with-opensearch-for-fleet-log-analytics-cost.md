---
title: replacing-splunk-with-opensearch-for-fleet-log-analytics-cost
description: '**Moving from Splunk Enterprise to OpenSearch: A Real-World Migration
  Log**...'
pubDate: '2026-12-13'
tags:
- engineering
- tech-blog
author: Yash
slug: replacing-splunk-with-opensearch-for-fleet-log-analytics-cost
---

**Moving from Splunk Enterprise to OpenSearch: A Real-World Migration Log**

We spent six months and $18k in failed POCs trying to justify keeping our Splunk Enterprise licenses. The vendor pricing model for our usage pattern was becoming untenable; we were paying for 50% of our capacity just to keep license limits from throttling our dashboards. We finally executed a full migration to OpenSearch (built on top of Elasticsearch) using Docker Compose and Kibana for the UI.

Here is the raw breakdown of the implementation, the specific trade-offs we hit in production, and where things broke when we scaled.

### The Architecture Decision: Why OpenSearch?

Splunk's architecture forces you to pay for ingestion volume regardless of how much you actually index it later (unless you buy extra storage tiers). We wanted a schema-less but structured document store with built-in aggregation capabilities.

We chose the **OpenSearch distribution** rather than raw Elasticsearch because:
1.  It includes pre-built security plugins and anomaly detection tools that match Splunk's feature set more closely out of the box.
2.  The pricing model is transparent (open core), allowing us to run on commodity hardware without per-core licensing fees.

### Implementation Phase 1: The Stack

We deployed a single-node cluster first to test stability, then expanded to a multi-master setup for HA before touching production data.

**Hardware Baseline:**
*   **Initial Test Node:** 4 vCPU, 16GB RAM, NVMe SSD (500GB).
*   **Production Target:** 2x 8 vCPU, 32GB RAM, NVMe (1TB) per node behind a load balancer.

**The Stack (Docker Compose for rapid iteration):**
We avoided managing native binaries initially to isolate dependency hell issues between OS versions and Java/Lucene jars.

```yaml
version: '3.8'

services:
  opensearch-1:
    image: opensearchproject/opensearch:latest
    environment:
      - cluster.name=split-brain-demo-cluster # Warning: Change this for production
      - node.name=node-1
      - discovery.type=single-node # Start single, switch to multi-node config later
      - bootstrap.memory_lock=true
      - OPENSEARCH_JAVA_OPTS=-Xms8g -Xmx8g
    ulimits:
      memlock:
        soft: -1
        hard: -1
      nofile:
        soft: 65536
        hard: 65536
    volumes:
      - opensearch_data1:/usr/share/opensearch/data
    deploy:
      resources:
        limits:
          memory: 20g

  kibana:
    image: docker.elastic.co/kibana/kibana:latest
    environment:
      SERVER_NAME: opensearch
      ELASTICSEARCH_HOSTS: https://opensearch-1:9200
    depends_on:
      - opensearch-1

volumes:
  opensearch_data1:
```

**Critical Configuration Notes:**
*   **Heap Size:** We locked `bootstrap.memory_lock=true`. If the system OOM-kills, Lucene segments get corrupted. On Linux, this requires disabling swap (`swapon --off`) before startup.
*   **Discovery Type:** Do not run `discovery.type=single-node` in a cluster that expects HA. It prevents node joining logic from initializing correctly on multi-node clusters. We switched to Gossip-based discovery once we introduced the second node.

### Phase 2: Data Ingestion and Schema Mapping

Splunk relies heavily on `sourcetype` and regex parsing at ingestion time. OpenSearch/Elasticsearch is schema-on-read by default, which initially felt risky for us.

**The Trap:**
We dropped raw JSON logs into the `_all` field (or no field if we were using the 7.x style index template). Later queries failed because fields weren't typed correctly.

**The Fix:** We implemented **Index Templates** at creation time. Before ingesting a single log line, we define the mapping:

```json
PUT /logs-http-*
{
  "settings": {
    "number_of_shards": 1,
    "refresh_interval": "5s"
  },
  "mappings": {
    "properties": {
      "timestamp": { "type": "date" },
      "client_ip": { "type": "ip" },
      "status_code": { "type": "integer" },
      "message": { "type": "text", "analyzer": "standard" },
      "@timestamp": { "type": "date" } 
    }
  }
}
```

**Ingestion Script (Python/Flask sidecar):**
We stopped using `curl` scripts and wrote a small Flask backend that accepts logs, validates the JSON schema against our template, and uses the NEST client for bulk indexing. This adds ~15ms latency but ensures data consistency before hitting the cluster.

```python
from elasticsearch import Elasticsearch
import json

es = Elasticsearch([{'host': 'opensearch-1', 'port': 9200}])

def ingest_logs(data):
    action_data = {
        "_index": "logs-http-" + datetime.now().strftime('%Y.%m.%d'),
        "_source": data,
        "_id": json.dumps(data), # Simple unique ID logic based on content for now
        "pipeline": "logs-pipeline" 
    }
    es.index(**action_data)
```

*Note: We later realized relying on `_id` derived from JSON content is bad for deduplication. We switched to UUID generation in the application layer.*

### Phase 3: Cost Savings and Licensing Reality

**Splunk Bill:** ~$12,000/mo (Enterprise + Data Load + Analytics).
**OpenSearch Cost:** Hardware amortization (~$2,500/mo for commodity servers) + AWS storage/EBS costs.

Total savings: ~$9,500/mo.

However, the "cost" isn't just financial. There is an operational cost we underestimated.

### Failure Modes and Trade-offs

#### 1. The "Single Node" Illusion
During our first two weeks, we ran a single node. When CPU spiked to >80% due to a misconfigured alert rule, the cluster became completely unresponsive for ingestion and search.
*   **Lesson:** A single node is *not* HA. If that machine reboots or gets network partitioned, the index is gone (if not replicated). We immediately added a second replica shard.
*   **Trade-off:** Replication uses 2x storage space. We had to provision extra disk capacity upfront.

#### 2. Security Model Drift
Splunk's security model is central: you have users and roles defined globally. OpenSearch uses X-Pack for security, but configuring this in a production environment requires careful planning of LDAP/AD integration vs. internal authentication.
*   **The Blunder:** We initially configured basic auth with hardcoded passwords in the `opensearch.yml`. This was acceptable for testing but fatal for prod.
*   **The Fix:** Deployed OpenSearch Dashboards, enabled X-Pack Security, and integrated our existing LDAP server. The startup time increased by ~45 seconds while SSL handshakes completed, but we gained RBAC controls.

#### 3. Query Language Migration (SPL vs. DSL)
Splunk's Search Processing Language (SPL) is powerful for ad-hoc filtering. OpenSearch uses a JSON-based query DSL.
*   **Pain Point:** Our monitoring scripts were full of SPL commands. We couldn't just `grep` and replace; the syntax is fundamentally different.
*   **Impact:** Had to rewrite all alerting logic in Python/Kibana Discover or use the Ingest Node pipeline for conditional logic. It took about 3 days of refactoring but eventually made our queries faster because we could index partial fields directly.

#### 4. Visualization Gap
Kibana dashboards look good, but they don't natively support some custom visualizations Splunk has out of the box without plugins.
*   **Workaround:** We used a mix of Kibana charts and custom Grafana dashboards connected to OpenSearch via the plugin. This added complexity to our deployment pipeline.

### Final Verdict

Replacing Splunk with OpenSearch is a valid move for cost reduction, but it requires a shift in engineering mindset:
1.  **Ownership:** You own the cluster health. Monitoring tools like Prometheus + Grafana scraping `/internal/node` endpoints became mandatory; we never want to be surprised by a node crashing without alerting.
2.  **Operational Overhead:** Managing upgrades, snapshots, and shard allocation is harder than paying Splunk support tickets. We had one major upgrade where the rolling restart logic failed on our master nodes due to network latency, resulting in a cluster split-brain scenario that we fixed manually by removing corrupt master files.
3.  **Data Quality:** The burden of maintaining schema integrity falls entirely on you. Garbage-in, garbage-out is more painful here because there is less magic regex parsing to hide bad data.

If you are moving from Splunk, start with a strict index template strategy and invest in cluster monitoring early. Don't let the "free" part of OpenSearch fool you into thinking it's zero-efficiency; it's just free money that demands your attention.
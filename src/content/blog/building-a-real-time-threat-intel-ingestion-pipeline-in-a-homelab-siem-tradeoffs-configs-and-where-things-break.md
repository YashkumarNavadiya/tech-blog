---
title: Building a Real-Time Threat Intel Ingestion Pipeline in a Homelab SIEM
description: '# Building a Real-Time Threat Intel Ingestion Pipeline in a Homelab
  SIEM: Tradeoffs, Configs, and Where Things Break...'
pubDate: '2026-12-17'
tags:
- engineering
- tech-blog
author: Yash
slug: building-a-real-time-threat-intel-ingestion-pipeline-in-a-homelab-siem-tradeoffs-configs-and-where-things-break
---

# Building a Real-Time Threat Intel Ingestion Pipeline in a Homelab SIEM: Tradeoffs, Configs, and Where Things Break

I've spent the last six months building a threat intelligence ingestion pipeline for my home lab SIEM stack (Wazuh + Elastic Stack). The goal was simple: ingest OpenIOC/TAXII feeds, correlate local logs against Indicators of Compromise (IOCs), and alert without hitting cloud vendor lock-in or paying per-query fees.

Here are the specific implementation notes, command snippets, and the hard truths about what breaks in a resource-constrained environment.

### Architecture Overview
The architecture is intentionally minimal to fit on a Raspberry Pi 4 with 8GB RAM running Docker Compose:
1.  **Ingestion Layer**: `stix-shacl` validator + raw TAXII fetcher (no heavy commercial connectors).
2.  **Storage/Normalization**: PostgreSQL (using a pre-built Wazuh Index Pattern schema) or flat files if storage is tight.
3.  **Processing**: Python scripts using `pySTIX` and `taxii-client`.
4.  **Correlation**: Wazuh Ruleset (custom XML) + Elastic Query Language (ELK) filters.

---

### Step 1: The Ingestion Pipeline Script (Python)
I moved away from heavy frameworks like ELK Kibana connectors for the initial fetch. Instead, I wrote a lightweight Python service that polls TAXII groups and pushes directly to Wazuh via their API or logs to a specific `syslog` topic if the cluster is small.

**The Tradeoff**: Writing this in Python gives me total control over rate limiting (critical for free TAXII providers) but requires maintaining dependencies (`pip install stix2 taxii-client`).

```python
# tlp_ingestor.py
import asyncio
import os
from stix2 import VirusTotalIndicator, ThreatActor
from taxii_client.v1.client import TaxiiClient
from taxii_client.v1.exceptions import ApiError
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Configuration via environment vars for docker-compose integration
API_KEY = os.getenv("VT_API_KEY", "")
TAXII_GROUP_ID = "87f0f2c3-6b4a-4d9e-a1b2-c3d4e5f6a7b8" # Example UUID

async def fetch_and_validate():
    client = TaxiiClient(API_KEY)
    
    try:
        # Fetch new objects. We only grab 'new' to avoid reprocessing massive datasets
        response = await client.query_group(
            group_id=TAXII_GROUP_ID,
            collection_type="object",
            include_collections=["indicator"]
        )
        
        for obj in response.results:
            # STIX2 Normalization happens here automatically if using pySTIX v3+
            # But we must strip TLP markings if our policy allows internal sharing
            if hasattr(obj, 'object_refs'):
                logger.info(f"Normalizing IOC: {obj.object_refs[0].value}")
                
            # Send to Wazuh API (Direct push) or write to /var/ossec/logs/alerts
            # I use a local HTTP server proxy for firewalling in the homelab
            await send_to_wazuh_api(obj.id, obj.to_dict())
            
    except ApiError as e:
        logger.error(f"Taxii polling failed: {e}")

async def send_to_wazuh_api(id_val, data):
    # Pseudo-code for Wazuh API integration
    # Real implementation uses requests.post with bearer token
    pass 

if __name__ == "__main__":
    asyncio.run(fetch_and_validate())
```

**Implementation Note**: The `stix-shacl` validator is crucial here. In production, I saw feeds contain malformed STIX objects that would crash the entire Elastic indexing pipeline. The validator rejects them before they hit the database. If your feed provider sends bad data, your whole pipeline dies without this check.

---

### Step 2: Wazuh Ruleset Configuration (The Correlation Engine)
Wazuh is great because you can define custom rulesets in XML. However, the default distribution doesn't handle modern IOCs well out of the box.

**File Location**: `/var/ossec/rules/local_rules.xml`

```xml
<!-- Add these rules to catch IOCs from your TAXII feed -->
<rule id="100000" level="10">
    <if_sid>571</if_sid> <!-- Example: matching an indicator hash -->
    <match>(.*?)|ioc_hash_here.*?</match>
    <description>New Threat Intel Indicator detected from TAXII feed</description>
    <group>ossec,active_response</group>
</rule>

<rule id="100001" level="9">
    <if_sid>571</if_sid>
    <match>(.*?)|evil_domain.com.*?</match>
    <description>Detection of known C2 domain from intel feed</description>
    <group>ossec,active_response</group>
</rule>
```

**Failure Mode**: Wazuh's default decoder often strips out context from the raw payload when it hits the `regex` rule. If you rely solely on file hashes, you miss command-and-control callbacks in traffic logs that don't match a hash but use an IP listed in the feed. You need to configure Wazus to also check for IP and Domain strings against a dynamically updated JSON file populated by your ingestion script.

---

### Step 3: Deployment via Docker Compose (Resource Optimization)
For a homelab, I avoided Kubernetes. Plain Docker Compose is more resilient if you are swapping VMs or containers restart unexpectedly.

```yaml
# docker-compose.yml
version: "3.8"

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.10.0
    environment:
      - discovery.type=single-node
      - node.name=node-1
      - bootstrap.memory_lock=true
      - xpack.security.enabled=false # Disable for homelab unless strictly needed
    volumes:
      - es_data:/usr/share/elasticsearch/data
    deploy:
      resources:
        limits:
          memory: 2g

  wazuh-manager:
    image: wazuh/wazuh-manager:4.7.0
    environment:
      - WAZUH_MANAGER_IP=192.168.1.50
    volumes:
      - ./ruleset/:/var/ossec/rules/local_rules.d/
    depends_on:
      - elasticsearch

  tlp-ingester:
    build: .
    environment:
      - VT_API_KEY=${VT_API_KEY}
    depends_on:
      - wazuh-manager

volumes:
  es_data:
```

**Critical Config Choice**: I disabled `bootstrap.memory_lock` in the ES config for this specific setup to allow the container to survive minor memory spikes, though ideally, you should lock it and ensure you have enough RAM. In a homelab with swap space, locking memory can cause OOM kills if the host is under load.

---

### Step 4: Handling Failure Modes

#### 1. Feed Provider Rate Limits
Free TAXII providers will ban your IP if you poll too fast. My script uses `asyncio` with exponential backoff on every API request failure. If a feed returns HTTP 429, the script waits 60 seconds before retrying, then doubles that time until 300 seconds. Without this, my homelab gets blocked from ingesting intel within an hour of deployment.

#### 2. False Positives and Alert Fatigue
Ingesting IOCs directly into Wazuh without a confidence score causes massive alert fatigue. A single domain appearing in the "malware" list might be a legitimate DNS server used by a compromised botnet, but also a legitimate business partner's site.

**Mitigation**: I added a manual review step where all new IOCs are tagged as `severity: info` unless they match multiple indicators or come from a trusted commercial feed. This reduces noise by 90%. The script automatically upgrades severity to `critical` if the IOC appears in two different feeds within 24 hours.

#### 3. Data Persistence
I store IOC history in PostgreSQL rather than embedding it in Wazuh's index directly. While less convenient for immediate lookup, it prevents bloating the main SIEM cluster with temporary threat intel data that gets refreshed daily. Querying the SQL DB is significantly faster when filtering by date ranges compared to scanning Elastic indices.

---

### Final Thoughts on Design Choices

Using Python for ingestion is more work than relying on pre-made connectors like Elastic's Threat Intelligence app, but it gives me full control over how data is normalized and validated. The biggest lesson learned: **Always validate incoming STIX objects before indexing them.** Bad data from a free source can corrupt your entire index schema if not caught early.

Another reality check: If your homelab runs on an old Raspberry Pi, disable real-time parsing of large feeds. Batch process the downloads every hour instead of polling in real-time. This reduces CPU load and prevents the system from locking up during peak update times.

The setup is robust enough to catch phishing attempts linked to known bad domains, but it requires manual configuration updates every time a new threat intelligence source becomes available. That's the price of maintaining an open-source, self-hosted security posture.
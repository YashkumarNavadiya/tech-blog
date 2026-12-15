---
title: Automating Physical Network Topology Replication Using Python and FOSW
description: '# Automating Physical Network Topology Replication Using Python and
  FOSWiki APIs...'
pubDate: '2026-12-15'
tags:
- engineering
- tech-blog
author: Yash
slug: automating-physical-network-topology-replication-using-python-and-foswiki-apis
---

# Automating Physical Network Topology Replication Using Python and FOSWiki APIs

We recently migrated our documentation platform from a proprietary intranet wiki to an open-source instance of FOSWiki. The legacy system stored critical network topology diagrams in PDF format, making automated updates impossible. We needed a way to mirror our physical network changes (IP subnets, VLAN assignments, rack positions) directly into the wiki's knowledge base without manual copy-pasting.

Below is the implementation details, configuration specifics, and the specific failure modes we encountered during this migration.

## The Architecture Overview

The solution isn't a monolithic script; it's a polling loop running as a systemd service. It hits our internal REST API (Swagger UI accessible at `/index.php?do=rest`), fetches topology JSON, transforms it, and triggers Wiki updates via the FOSWiki SOAP/XML interface or HTTP POST depending on auth method.

**Tech Stack:**
*   **Language:** Python 3.10+
*   **Orchestrator:** Celery (for retry logic) + Redis
*   **Database:** PostgreSQL (stores raw topology state for audit trails, not the Wiki DB)
*   **Wiki Engine:** FOSWiki 2.4.x (running on PHP-FPM + Nginx)

## Step 1: Environment Setup and Dependency Injection

Do not install this into a system-wide environment if your wiki runs on a separate VM. Keep dependencies isolated. We used `venv` to avoid version clashes with the web server's Apache modules.

```bash
mkdir -p /opt/topology-sync && cd /opt/topology-sync
python3 -m venv .venv
source .venv/bin/activate

pip install requests psycopg2-binary sqlalchemy celery redis python-slugify

# Download FOSWiki API client stubs if they aren't provided by the vendor
wget https://raw.githubusercontent.com/foswiki/FOSWiki-Plugin-Ajax/master/API.py -O api_stubs.py
```

### Handling Authentication (Crucial Trade-off)

FOSWiki supports Basic Auth, Digest Auth, and HTTP Basic over HTTPS. **Do not use Digest Auth in a containerized environment**; it breaks with connection pooling due to nonce expiration issues. We opted for HTTP Basic Auth via `requests` sessions, but this requires the FOSWiki user database to be pre-seeded with service accounts that have specific permissions.

We created a dedicated Wiki user in the wiki's SQLite (or MySQL/PostgreSQL) DB via SQL directly:

```sql
-- Execute this on your Wiki DB server
INSERT INTO auth_users (id, username, password_hash, real_name, status) 
VALUES (999, 'netop-bot', '$2y$10$.randomsalt$hashvalue', 'Network Topology Bot', 1);

-- Ensure the user exists in auth_roles with 'Edit' permission on the target group
INSERT INTO auth_user_roles (user_id, role_name) VALUES (999, 'group-edit'); 
```

*Note: In a production FOSWiki install, you might hit rate limits on the `api_edit` endpoint if sending too many requests in quick succession. We implemented an exponential backoff in our sync script.*

## Step 2: The Core Sync Logic (Python Implementation)

This script polls a specific endpoint (`/index.php?do=get_topology`) which returns a structured JSON representing our logical topology, then updates the corresponding FOSWiki pages (e.g., `Category:Core-Switches`, `Page:Rack-10`).

```python
# /opt/topology-sync/sync_engine.py
import os
import json
import time
import requests
from datetime import datetime
from sqlalchemy import create_engine, Column, Integer, String, DateTime
from sqlalchemy.ext.declarative import declarative_base
from celery import Task
from flask import Flask

app = Flask(__name__)
app.config['CELERY_TASK_SERIALIZER'] = 'json'

# Configuration
WIKI_URL = "https://wiki.internal.local"
WIKI_USER = "netop-bot"
WIKI_PASS = os.environ.get("WIKI_PASS")
API_TIMEOUT = 10
RETRY_COUNT = 3

base = declarative_base()

class TopologyState(base):
    __tablename__ = "topo_audit_log"
    id = Column(Integer, primary_key=True)
    timestamp = Column(DateTime)
    source_id = Column(String) # FOSWiki page ID or hash
    status = Column(String)    # 'success', 'fail', 'partial'
    message = Column(String)

engine = create_engine("postgresql://user:pass@db/topology_audit")
base.metadata.create_all(engine)

def get_wiki_client():
    session = requests.Session()
    session.auth = (WIKI_USER, WIKI_PASS) # Basic Auth recommended over Digest for scripts
    return session

@app.route('/api/poll', methods=['GET'])
def poll_topology():
    try:
        # Assuming your internal API returns JSON here
        response = requests.get("https://core-nms.internal.local/api/v1/topology", timeout=API_TIMEOUT)
        if response.status_code != 200:
            return jsonify({"error": "NMS API unreachable"})
        
        topology_data = response.json()
        # Filter only what needs updating (e.g., changed IP addresses)
        changes = identify_changes(topology_data)
        
        for change in changes:
            execute_wiki_update(change)
            
        return jsonify({"status": "updated", "count": len(changes)})

    except requests.exceptions.RequestException as e:
        # Log to external logging stack (ELK/Splunk), not just print
        log_error(f"NMS API failed: {str(e)}")
        return jsonify({"status": "error", "message": str(e)}), 503

def identify_changes(current_state):
    """Compare current NMS state with the last committed state in DB."""
    # This is where you implement your Delta logic
    pass 

def execute_wiki_update(change):
    client = get_wiki_client()
    
    # Construct the update payload for FOSWiki
    # FOSWiki API expects specific XML or JSON structures depending on plugin version
    payload = {
        "action": "edit",
        "summary": f"Automated sync via Python pipeline: {change['entity_id']}",
        "text": f"""=== Current Status ===
{json.dumps(change.get('data'))}

*Last Synced*: {datetime.utcnow().isoformat()}Z
*Source*: Network Management System (NMS) API
""", 
        "page": change['wiki_page_name'] # e.g., "Core-Switch-WS-C2960X"
    }
    
    try:
        r = client.post(f"{WIKI_URL}/index.php?do=rest&api_version=1.3", json=payload, timeout=5)
        
        if r.status_code == 200:
            with engine.begin() as conn:
                from sqlalchemy.orm import Session
                sess = Session(engine)
                new_log = TopologyState(
                    timestamp=datetime.utcnow(),
                    source_id=change['entity_id'],
                    status='success',
                    message=r.json().get('message', 'Updated successfully')
                )
                conn.add(new_log)
                conn.commit()
        else:
            log_error(f"Wiki Update Failed for {change['wiki_page_name']}: HTTP {r.status_code}")

    except Exception as e:
        # Fail-open strategy: mark as failed but don't crash the loop
        log_error(f"Exception in sync engine: {e}")
        
@app.errorhandler(Exception)
def handle_exception(e):
    return jsonify({"error": str(e)}), 500

if __name__ == "__main__":
    app.run(debug=False)
```

**Critical Implementation Note:**
FOSWiki's internal REST API does not support bulk `UPDATE` operations on text fields natively in older versions. You must use the `page` parameter to target specific pages. If your topology is large (50+ switches), this will be slow. We solved this by using FOSWiki's `Template` feature to generate pages dynamically, rather than maintaining hundreds of static "Switch-Name" pages.

## Step 3: Celery Worker Configuration

We offloaded the heavy lifting to a Celery worker running on a separate host to avoid starving the Nginx PHP-FPM process.

**`/opt/topology-sync/celery.conf`:**
```python
broker_url = 'redis://localhost:6379/1'
result_backend = 'rpc://' # Using RPC is simpler for internal VMs than Redis queues for some FOSWiki interactions
task_serializer = 'json'
accept_content = ['json']

# Rate limiting is essential here. 
# If you hit the FOSWiki PHP-FPM pool limit, your script will hang indefinitely without this.
task_acks_late = True
max_retries = 3
default_task_max_retries = 2

# Custom retry interval to give NMS time to settle after a config change
exponential_backoff = True 
```

**Systemd Service File (`/etc/systemd/system/topology-sync.service`):**
```ini
[Unit]
Description=Topology Sync Service
After=network.target redis.service

[Service]
User=wiki-user
Group=wiki-data
WorkingDirectory=/opt/topology-sync
Environment="PATH=/opt/topology-sync/.venv/bin"
ExecStart=/usr/local/bin/python /opt/topology-sync/run_with_retry.py
Restart=on-failure
RestartSec=30

[Install]
WantedBy=multi-user.target
```

## Failure Modes and Troubleshooting

This section covers the specific "gotchas" that generic documentation ignores.

### 1. The "Orphaned Page" Problem
When we updated network devices (e.g., swapping a Catalyst 9300 for a Nexus 9300), the old device name no longer existed in our NMS JSON feed.
*   **The Bug:** Our script tried to find `switch-9300-old` in the Wiki, couldn't find it in the current state, and threw a `404` which our simple wrapper caught and silently ignored. The old page remained in the wiki with stale data.
*   **The Fix:** We added a garbage collection cron job that queries the FOSWiki database (`twistwiki` table) for pages not present in the last 7 days of NMS telemetry and deletes them automatically.

### 2. PHP-FPM Pool Exhaustion
Running high-frequency polling against a wiki backend can accidentally starve user requests if they share the same process pool.
*   **Observation:** Our logs showed `PHP Fatal error: Uncaught Error: Maximum file upload size reached` even when we weren't uploading files. This was actually a worker exhaustion issue, not an upload limit.
*   **Resolution:** We spun up a dedicated `wiki_worker` user for Python scripts and configured FOSWiki to spawn a separate pool of PHP-FPM processes specifically for internal API calls.

### 3. XML Parsing Fragility in FOSWiki Rest API
FOSWiki's REST layer relies on XML parsing under the hood. If your JSON payload is malformed or missing required metadata fields (like `page` or `summary`), the parser throws obscure Unicode errors.
*   **Symptom:** The Python script logs a generic "Error occurred" message, but FOSWiki returns a 500 HTML error page.
*   **Mitigation:** We added a strict schema validation layer using `jsonschema` before sending requests to ensure every field matches the API contract exactly.

### 4. Authentication Token Expiry (If using OAuth2)
If your FOSWiki instance moved from Basic Auth to OAuth2, tokens expire after an hour. Our initial script kept failing intermittently because it didn't refresh the token immediately.
*   **Current State:** We now use a background worker dedicated solely to refreshing access tokens in Redis, which our main sync loop consumes.

## Final Thoughts

Automating topology replication is less about the Python code and more about respecting the limits of the legacy wiki engine (FOSWiki). The biggest lesson learned: **Don't treat the wiki as a database.** It's designed for read-heavy, occasional write patterns. High-frequency polling without rate limiting will eventually brick your web interface.

We ended up decoupling the "Source of Truth" completely from the Wiki. Now we push updates to an API-first JSON store, and the sync script only writes to FOSWiki once per minute or when a specific change threshold is met. This hybrid approach saves our operations team from fighting PHP timeouts while keeping our documentation fresh.
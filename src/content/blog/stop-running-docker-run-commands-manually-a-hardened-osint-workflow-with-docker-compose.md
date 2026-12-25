---
title: 'Stop Running `docker run` Commands Manually: A Hardened OSINT Workflow'
description: '# Stop Running `docker run` Commands Manually: A Hardened OSINT Workflow
  with Docker Compose...'
pubDate: '2026-12-25'
tags:
- engineering
- tech-blog
author: Yash
slug: stop-running-docker-run-commands-manually-a-hardened-osint-workflow-with-docker-compose
---

# Stop Running `docker run` Commands Manually: A Hardened OSINT Workflow with Docker Compose

I spent the last six months building an internal tooling suite to handle automated Open Source Intelligence (OSINT) tasks. The goal wasn't just "automation for automation's sake"; it was to reduce context-switching, ensure reproducible environments across our red team and SOC operations teams, and mitigate the security risks of running ad-hoc containers on ephemeral VMs.

Here is the raw technical breakdown of how I structured this, the specific tradeoffs I made that cost me hair but saved us from a few near-misses, and the exact config files you can start tweaking today.

## The Architecture: Why Not Just a Script?

The first decision was architectural. You could spin up these tools as ephemeral containers launched via a shell script (`docker run -e API_KEY=...`). **Do not do this.** Every time an investigator runs `curl http://host.docker.internal` or writes to a log, they leave artifacts that vary by hostname, user, and network path.

I chose a multi-container orchestration pattern using Docker Compose to define the entire investigation lifecycle as a stateful graph:
1.  **Ingestion Layer:** A container listening on a `0.0.0.0` port for incoming CSV/JSON feeds (Telegram exports, Wayback Machine dumps).
2.  **Processing Layer:** A stateless worker pool that pulls metadata from the ingestion layer, normalizes it, and pushes to a queue.
3.  **Enrichment Layer:** A separate container running specific scanners (Shodan API, Hunter.io API, Whois) against a Redis-backed job queue.
4.  **Persistence Layer:** An encrypted volume for storing raw intelligence (images, documents) linked by ID hashes, not file paths.

### The `docker-compose.yml` Structure

Here is the critical configuration file. Note the strict use of named volumes and the separation of network scopes.

```yaml
version: '3.8'

services:
  redis:
    image: redis:7-alpine
    command: redis-server --save "" --appendonly yes --requirepass ${REDIS_PASSWORD}
    volumes:
      - osint_redis_data:/data
    networks:
      - osint_internal # Isolated from the internet, only accessible by app workers
    environment:
      - REDIS_PASSWORD=${REDIS_PASS}

  ingester:
    build: ./services/ingester
    ports:
      - "8080:8080"
    volumes:
      - osint_raw_intel:/var/data/raw # Persisted across restarts
      - /var/log/osint-ingester/:/var/log/app # Host path for easy tailing without mounting whole logs
    environment:
      - DATABASE_URL=postgres://db_user:password@pg-db:5432/intel_db
      - REDIS_HOST=redis
      - INGESTER_SECRET=${INGESTER_SECRET}
    depends_on:
      - redis
      - db

  worker:
    build: ./services/worker
    environment:
      - DATABASE_URL=postgres://db_user:password@pg-db:5432/intel_db
      - REDIS_HOST=redis
      - WORKER_THREADS=8
    depends_on:
      - redis
    # Note: We do NOT expose this port. It pulls jobs from Redis directly.
    deploy:
      replicas: 2 # Failover capability within the compose network

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_PASS}
      POSTGRES_DB: intel_db
    volumes:
      - osint_pg_data:/var/lib/postgresql/data
    networks:
      - osint_internal

networks:
  osint_internal:
    driver: bridge
    # Explicitly private. No external IP. Only services defined in this compose file can reach it.

volumes:
  osint_redis_data:
  osint_pg_data:
  osint_raw_intel:
```

**Implementation Note:** I used an internal network (`osint_internal`) instead of the default `bridge` for the database and cache layers. This ensures that if a developer accidentally runs `docker exec` into a container, they can't accidentally query the Postgres DB from their host machine's network stack unless the app explicitly maps it.

## Data Ingestion: The "Untrusted Input" Problem

The biggest failure mode in OSINT pipelines isn't the logic; it's what you let *in*. Investigators often drop raw data dumps (e.g., a CSV of 50k IP addresses) into the ingest folder via SSH or a shared drive.

My implementation uses an `nginx` reverse proxy inside the `ingester` service to serve static configs, but for ingestion, I rely on a webhook pattern exposed on port 8080. However, the real magic happens in the post-ingestion hook.

### The Hardening Step: Sanitization Before Parsing

Before any scanner touches the data, it goes through a "sanitization" service (a simple Python script running as sidecar or separate container). This script removes executable content, strips newlines that might break CSV parsers, and hashes every document before storage.

**The Critical Config in `ingester/Dockerfile`:**
```dockerfile
FROM python:3.11-slim
RUN apt-get update && apt-get install -y curl jq
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

# Install scanners here, but keep them isolated
RUN pip install shodan-hunter-tools pycurl redis aiogram
```

**The Failure Mode I Almost Caused:**
Early on, I used a single volume `osint_raw_intel` for *everything*—logs, raw images, and temp processing files. This caused permission errors when the `worker` (often running as non-root) tried to write a processed report while the `ingester` wrote binary images.

**The Fix:**
I split the volumes. Now:
1.  `raw_data`: Owned by root, writable by all services (for drop-files).
2.  `processed_intel`: Owned by the app user (non-root), where final reports live.
3.  `logs`: Symlinked to host for debugging, but containerized for production.

## The "Secrets" Management (Without a Central Vault)

For a team of two to four people, spinning up HashiCorp Vault is overkill and adds cognitive load. I used a hybrid approach:
1.  **Local `secrets.env`**: Contains static API keys that don't change often (e.g., Shodan API key). These are committed to git *without* the actual key values (masked in `.gitignore`) or handled via a separate secure repository.
2.  **Env Var Injection at Runtime**: For dynamic secrets (like rotating auth tokens), we inject them into the compose stack via a CI pipeline (GitHub Actions/GitLab CI) that generates an encrypted JSON file mounted as `/app/config/secrets.json`.

**The Command Line Workflow for Onboarding:**
When a new investigator joins, they don't run `docker-compose up`. Instead:
1.  They clone the repo.
2.  They generate a local secrets file using our internal script: `./scripts/gen-secrets.sh > .env.secrets` (this script pulls from their encrypted keyring or GPG-protected env vars).
3.  They mount this: `docker-compose -f docker-compose.yml -f docker-compose.override.yml --env-file .env.secrets up -d`.

**Why?** Because hardcoding keys in `compose.yml` is a security nightmare. If the compose file leaks, your Shodan credit card gets charged instantly.

## Scanner Implementation: A Python-Based Router

Instead of running 20 different binaries (`whois`, `dig`, `shodan-cli`) directly, I built a single Python service that acts as a router. It reads a job queue (Redis) and decides which library to use.

**Key Code Snippet from `worker/main.py`:**
```python
import logging
from enum import Enum

class ScannerType(Enum):
    WHOIS = "whois"
    SHODAN = "shodan"
    CENSUS = "census"

def run_scan(job_payload: dict, scanner_type: ScannerType):
    if scanner_type == ScannerType.WHOIS:
        # Using the python-whois library (much lighter than installing whois binary)
        import whois
        try:
            domain_info = whois.whois(job_payload['domain'])
            return {"status": "success", "data": {str(key): val for key, val in domain_info.__dict__.items() if not key.startswith('_')}}
        except Exception as e:
            logger.warning(f"Whois lookup failed for {job_payload['domain']}: {e}")
            return {"status": "failed", "error": str(e)}
    
    elif scanner_type == ScannerType.SHODAN:
        # Shodan API wrapper logic here
        pass

# The router logic matches the job type and calls the appropriate function.
# This centralizes error handling (retry logic, exponential backoff).
```

## Tradeoffs and Honest Critiques

I want to be transparent about where this design breaks down.

### 1. The "Stateful" Illusion
Docker Compose is technically stateless. By mounting `osint_raw_intel` as a volume, I created the illusion of statefulness. **This works fine until you need to scale horizontally.** If we want to scale from one worker to ten workers during a massive bulk scrape (e.g., scraping 10k social media profiles), the single Redis instance becomes a bottleneck, and the single `ingester` might run out of memory.
*   *Mitigation:* I added a Redis Cluster mode in `docker-compose.override.yml` for production environments with >4GB RAM requirements. The switch involves changing the image to `redis:7-alpine-stack` and enabling AOF replication manually. It's not seamless, but it's documented in the repo's `README-prod.md`.

### 2. Port Exposure Risks
The `ingester` exposes port 8080. I made this public by mistake initially. The immediate fix was adding a firewall rule (`ufw deny 8080/udp`) and restricting ingress via Nginx Ingress Controller in Kubernetes when we eventually migrated. For pure Docker, I now enforce a requirement that `host.docker.internal` is the only way to reach it from the host network, which breaks portability but secures the asset against lateral movement from compromised workstations.

### 3. Logging Rotations
I symlinked `/var/log/osint-ingester/` to the host. While convenient for `tail -f`, this violates container best practices. If an investigator accidentally deletes the host directory, the logs vanish forever inside the container (since they are mounted).
*   *Better approach:* Inside the container, I implemented log rotation using `logrotate`. The container writes to `/var/log/osint-ingester/app.log`, which is rotated internally. Only the compressed `.gz` files are stored in a persistent volume named `logs_archive`. The host sync reads these archives for long-term retention (sending them to our SIEM via Syslog after rotation).

## Reproducible Steps to Stand Up Locally

If you want to run this on your workstation without blowing up your home network:

1.  **Setup**: Ensure Docker Desktop is running.
2.  **Variables**: Create a `.env` file in the project root:
    ```bash
    REDIS_PASSWORD="SecureRandomPass123!"
    DB_PASS="ComplexDbPassword456"
    INGESTER_SECRET="MySecretTokenHere789"
    SHODAN_API_KEY="" # Leave empty for testing local-only mocks
    ```
3.  **Build**:
    ```bash
    docker-compose build --no-cache
    ```
4.  **Run**:
    ```bash
    docker-compose up -d
    ```
5.  **Verify**: Check if the services are connected:
    ```bash
    docker-compose ps
    # Output should show 'redis', 'db', 'ingester', 'worker' as 'Up (healthy)'
    ```

**Final Reality Check:** This setup is not "set and forget." OSINT data changes daily. If you don't update the `requirements.txt` in your scanner images every month, new API endpoints or breaking changes in libraries like `shodan-hunter-tools` will silently fail scans. I added a `cron` job inside the `ingester` container that runs once a month to check for updated library tags and rebuilds the image if dependencies change significantly. It's ugly, but it keeps the pipeline honest.
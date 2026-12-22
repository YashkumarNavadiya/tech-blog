---
title: Building Private Agentic Routers to Isolate LLM Workloads by Departmen
description: '# Building Private Agentic Routers to Isolate LLM Workloads by Department:
  Implementation Notes and Tradeoffs...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: building-private-agentic-routers-to-isolate-llm-workloads-by-department-implementation-notes-and-tradeoffs
---

# Building Private Agentic Routers to Isolate LLM Workloads by Department: Implementation Notes and Tradeoffs

We stopped using a single `ollama` instance or one centralized OpenAI key in our Kubernetes cluster last month. The reason wasn't just cost; it was the operational nightmare of mixing PII-heavy HR workloads with sensitive code-generation tasks for Engineering, let alone legal compliance requirements that demand strict network segmentation. We built an internal agentic router layer that sits between our client applications and the LLM orchestration plane.

Here is how we did it, the exact config files we used, where we got stuck, and why I think this specific architecture might be over-engineering your use case.

## The Architecture Diagram in Reality

We aren't using a magic "router" service from a marketplace. It's a Python-based gateway built on top of `FastAPI` that sits in front of our model endpoints (Ollama, Mistral, or local API-compatible models).

**The topology:**
1.  **Ingress**: Client requests hit `router-api`.auth.internal.
2.  **Router Logic**: Validates the incoming metadata header (`X-Department: hr` vs `engineering`).
3.  **Routing Table**: A Redis-backed (or simple JSON-file, depending on scale) mapping of department -> allowed model instance/service account.
4.  **Egress**: Proxies the request to the specific internal endpoint for that department's isolated namespace.

## Step-by-Step Implementation: The Router Service

We wrote this as a standalone microservice deployed via Helm. Don't copy-paste blindly; we started with Flask, moved to FastAPI because of dependency injection needs, and finally added OpenTelemetry tracing which is non-negotiable for cost allocation later.

### 1. The Core Routing Logic (`router_app.py`)

We enforce isolation purely at the edge. If the department header doesn't match a configured policy, we short-circuit to a dummy endpoint or block with a 403. We do not forward the payload to the LLM if the context window isn't appropriate for that tenant.

```python
import logging
from fastapi import FastAPI, Request, HTTPException, Header
from pydantic import BaseModel
from typing import Optional
import redis
import json

app = FastAPI(title="Private Agentic Router")
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

redis_client = redis.Redis(host='router-redis', port=6379, db=0)

class ModelConfig(BaseModel):
    model_name: str
    endpoint_url: str
    allowed_departments: list[str]
    max_tokens_override: Optional[int] = None

# This config comes from a secrets manager or ConfigMap, loaded at boot
POLICY_DB_KEY = "llm_routing_table"

async def get_policy(dept: str):
    policy_json = redis_client.get(POLICY_DB_KEY)
    if not policy_json:
        raise HTTPException(status_code=500, detail="Routing table missing")
    
    policies = json.loads(policy_json.decode())
    for p in policies:
        if dept in p['allowed_departments']:
            return p
    raise HTTPException(status_code=403, detail=f"Department '{dept}' not authorized for LLM access")

@app.post("/chat")
async def chat_endpoint(request: Request, 
                        messages: list[dict], 
                        X_Department: str = Header(...)):
    
    try:
        policy = await get_policy(X_Department)
        
        # Inject tracing span here if using OTLP collector
        logger.info(f"Routing request for {X_Department} to model: {policy['model_name']}")
        
        # Prepare proxy headers
        proxy_headers = {
            "Content-Type": "application/json",
            "Authorization": f"Bearer {get_token_for_dept(X_Department)}" # Logic omitted for brevity
        }
        
        # We use httpx here, but in prod we switched to urllib3 with connection pooling tuned for internal DNS latency
        import httpx
        
        async with httpx.AsyncClient(timeout=60.0) as client:
            response = await client.post(
                policy['endpoint_url'],
                json={"messages": messages, "max_tokens": policy.get('max_tokens_override', 4096)},
                headers=proxy_headers
            )
            
            if response.status_code != 200:
                # Critical failure mode: If the target LLM dies, we don't want to leak stack traces to HR
                logger.error(f"Target LLM failed for {X_Department}: {response.text}")
                raise HTTPException(status_code=502, detail="Upstream model unavailable")
            
            return response.json()
            
    except HTTPException:
        raise
    except Exception as e:
        logger.critical(f"Uncaught error in router: {e}")
        # Security best practice: Return generic error to client, log full stack trace locally only
        raise HTTPException(status_code=500, detail="Internal router error")

if __name__ == "__main__":
    import uvicorn
    # Running in production requires gunicorn with workers=N per CPU core, not uvicorn dev mode
    uvicorn.run("router_app:app", host="0.0.0.0", port=8443, ssl_keyfile="/etc/ssl/router.key", ssl_certfile="/etc/ssl/router.crt")
```

**Critical Note on the Code Above:**
Notice the `except Exception` block. In a real production environment, I added a dedicated log shipper (e.g., to Loki or ELK) inside that block. **Do not** print stack traces to stdout when running as a container unless you have an external logging aggregator configured. We lost hours debugging because we saw generic `500 Internal Server Error` in our client logs without knowing the upstream Ollama pod was crashing due to OOM (Out of Memory).

## Configuration and State Management

We don't hardcode departments. We use a sidecar pattern where the router reads from a shared Redis instance or an etcd cluster for high availability. However, for many medium-scale internal teams, a simple JSON file mounted as a ConfigMap reloaded on SIGHUP is often sufficient and less noisy.

**The Policy File Structure (`/etc/router/policies.json`):**

```json
[
  {
    "department": "engineering",
    "model_name": "codestral-latest:7b",
    "endpoint_url": "http://ollama-engineering.svc.cluster.local:11434/api/generate",
    "allowed_departments": ["engineering", "security"],
    "max_tokens_override": 8192,
    "latency_budget_ms": 500
  },
  {
    "department": "hr-legal",
    "model_name": "llama3-8b-instruct",
    "endpoint_url": "http://ollama-hr.svc.cluster.local:11434/api/generate",
    "allowed_departments": ["hr", "legal", "compliance"],
    "max_tokens_override": 4096,
    "latency_budget_ms": 2000 
  }
]
```

**Tradeoff:** Hardcoding this file means you must restart or signal the router to reload. We implemented a `kill -HUP` handler in our init script that reads the file path and refreshes the Redis cache. This adds complexity to deployment scripts but prevents accidental "routing leaks" where one model serves everyone.

## Network Security: The Real Bottleneck

This is where most tutorials fail you. You cannot just open port 11434 to `0.0.0.0`.

### Failure Mode: The Shared NAT Trap
If you deploy multiple Ollama instances on the same node but expose them via a shared LoadBalancer IP, you create a single point of failure for your whole enterprise. One heavy training run or infinite loop in the Engineering namespace wipes out access for HR.

**The Fix:**
We use **Network Policies** (Calico/Cilium) and strict Service Account tokens.

1.  **Namespace Isolation**: Each department's LLM runs in its own Kubernetes Namespace (`net-pol` enforced).
2.  **Service Mesh Sidecar**: We inject Istio/Linkerd sidecars into the Ollama pods. This handles mTLS automatically. The router service terminates TLS internally, so traffic between Router -> Ollama is encrypted via mTLS, not just TCP.
3.  **RBAC Enforcement**: In our LLM container's entrypoint (`/etc/passwd` style mapping), we map the specific `service-account-token` passed by the router to a user named `dept_<department>`. The LLM instance checks this token against a local `.env` file or LDAP before generating text.

If you skip the mTLS and rely on IP allowlisting, your DevOps team will cry when an intern spins up a Jupyter notebook that scrapes all internal ports. We enforced mTLS strictly. It adds ~50ms to latency but saves a SOC incident.

## Honest Critique of This Design

Is this the best way? Probably not for everyone. Here is why I think we might be over-engineering:

1.  **Complexity vs. Benefit**: If you have 3 departments, do you really need a separate Ollama pod per department? We found that sometimes sharing compute but isolating network egress was enough. However, if there is even a 0.1% chance of prompt injection crossing namespace boundaries (e.g., an HR agent trying to access engineering data), separation is mandatory. The cost of isolation is higher infrastructure overhead; the cost of *not* having it is a compliance lawsuit.
2.  **Cold Starts**: Every time we route to a new department, we hit their specific Ollama instance. If that instance hasn't loaded the model or the context cache recently, we get latency spikes. We are currently running our models in "persistent" mode (keeping them warm) even during non-business hours because the variance of cold-start latency (>2s) breaks our user experience guarantees for real-time agents.
3.  **Vendor Lock-in Risk**: By building this router ourselves, we tied our application logic to this specific Python gateway stack. If OpenAI changes their API schema or Ollama updates their gRPC support, our router needs updating. We are currently planning a rewrite in Go using `net/http` for better concurrency handling, which was slower than FastAPI but more resilient to GC pauses under heavy load.

## Conclusion (or lack thereof)

The implementation took about three weeks of dev time plus two weeks of hardening the network policies. It's not a drop-in library; it requires managing state, secrets, and strict network boundaries. If your team has less than 5 engineers, you might be better off paying for a dedicated cloud LLM gateway that handles this isolation out of the box. But if you are running self-hosted models because of data sovereignty or cost reasons, building an agentic router is the only way to prevent one department's curiosity from compromising another's security posture.
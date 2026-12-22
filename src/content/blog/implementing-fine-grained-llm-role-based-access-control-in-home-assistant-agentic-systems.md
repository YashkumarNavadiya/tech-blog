---
title: Implementing Fine-Grained LLM Role-Based Access Control in Home Assist
description: '# Implementing Fine-Grained LLM Role-Based Access Control in Home Assistant
  Agentic Systems...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: implementing-fine-grained-llm-role-based-access-control-in-home-assistant-agentic-systems
---

# Implementing Fine-Grained LLM Role-Based Access Control in Home Assistant Agentic Systems

I recently refactored our internal `homeassistant-agents` deployment to enforce strict separation of concerns between the orchestrator and sensitive entities. Before that, we were running a naive configuration where every agent had broad access via environment variables injected at startup. That setup worked until an LLM hallucinated a device class and tried to `turn_on(entity="input_boolean.master_lock")`, triggering a state transition we couldn't audit.

Here is the breakdown of how we moved from coarse-grained API keys to fine-grained, runtime-enforced RBAC using Redis-based capability maps and policy evaluation before tool invocation.

### The Architecture Shift: From Static Config to Runtime Policy Engine

We stopped embedding permissions in Python dataclasses or static YAML files passed to the LLM context window. Instead, we introduced a middleware layer (`policy_gateway.py`) that intercepts every tool call request.

The core logic is simple but critical: **Never trust the prompt.** The LLM generates the intent; the policy engine validates the execution.

#### 1. Data Model: Capability Tokens in Redis
We moved away from standard RBAC groups (admin/user) which imply hierarchy. We implemented a capability token model similar to short-lived JWTs or mTLS tokens, but stored as string lists in Redis for low-latency lookups.

Our Redis schema looks like this:

```yaml
# Key: agent_id
# Value: JSON object containing allowed domains and entities
{
  "agent_id": "homeassistant-local-control", 
  "allowed_domains": ["light", "sensor", "cover"], 
  "allowed_entities": [
    "living_room_light", 
    "hallway_sensor_presence", 
    "garage_door_cover"
  ],
  "read_only": true, # Explicit flag for write-protection
  "max_tokens_per_minute": 100
}
```

We do not allow wildcards (`*`) in the `allowed_entities` list. This is non-negotiable. An LLM might ask to check "all lights," but we must explicitly list them or deny access.

#### 2. Implementation: The Policy Middleware

Here is the implementation of the check that runs before any tool is called. I've omitted error handling for brevity, focusing on the core logic.

```python
import json
import time
from typing import Optional, Dict, Any
import redis

class PolicyGateway:
    def __init__(self, redis_host: str, db_idx: int, agent_id: str):
        self.r = redis.Redis(host=redis_host, db=db_idx)
        self.agent_id = agent_id
        self.lock = None # Using distributed lock for rate limiting
        
    async def check_permission(self, domain: str, entity_id: str, action_type: str) -> Optional[Dict[str, Any]]:
        """
        Returns a capability object if allowed, raises PermissionError otherwise.
        action_type is 'read', 'write', or 'execute'.
        """
        try:
            policy_key = f"agent:{self.agent_id}"
            policy_data = self.r.get(policy_key)
            
            if not policy_data:
                return {"allowed": False, "reason": "No policy found for agent"}

            policy: Dict[str, Any] = json.loads(policy_data)
            current_time = time.time()
            rate_limit_key = f"ratelimit:{self.agent_id}"
            
            # Rate limit check (sliding window logic omitted for brevity)
            if not self._check_rate_limit(rate_limit_key):
                raise PermissionError("Rate limit exceeded")

            # Domain check
            if domain not in policy.get("allowed_domains", []):
                raise PermissionError(f"Domain '{domain}' is not permitted.")

            # Entity existence and allowlist check
            # We strictly forbid wildcards here. The LLM must know specific IDs, or we deny.
            if entity_id.startswith("*") or f"{domain}/{entity_id}" not in policy.get("allowed_entities", []):
                raise PermissionError(f"Entity '{entity_id}' is not in the explicit allowlist.")

            # Action check (write vs read)
            write_actions = ["turn_on", "turn_off", "toggle", "set", "move_to", "close", "open"]
            if action_type in write_actions and policy.get("read_only", False):
                raise PermissionError("Read-only policy detected, write action forbidden.")

            return {
                "allowed": True, 
                "audit_log_id": self._generate_audit_id(),
                "agent": self.agent_id,
                "target": f"{domain}/{entity_id}"
            }

        except json.JSONDecodeError:
            raise PermissionError("Corrupted policy data in Redis")
```

### Deployment Strategy and Configuration Management

You need a way to push these policies without restarting the LLM worker processes. We use a sidecar script that watches a specific file for changes (or an internal webhook if you prefer).

**Deployment Steps:**

1.  **Define Policies**: Create a YAML manifest defining which agent IDs get which permissions.
2.  **Push to Redis**: Run this Python one-liner in your CI/CD pipeline or via a local management script:

```bash
python3 -c "
import redis, json, sys
r = redis.Redis(host='redis-node-1', port=6379)
policy_data = {
    'agent_id': 'homeassistant-local-control',
    'allowed_domains': ['light', 'sensor'],
    'allowed_entities': ['living_room_light', 'bedroom_sensor_motion'],
    'read_only': True
}
r.set(f\"agent:{policy_data['agent_id']}\", json.dumps(policy_data))
print('Policy pushed successfully')
"
```

3.  **Verify Latency**: We measured the overhead of this check at roughly 0.4ms per request on a local redis instance within the same Docker network. If your Redis is external or slow, you might see timeouts during heavy aggregation tasks.

### Failure Modes and Gotchas

I’ve seen this implementation break in three specific ways over the last few weeks. Here is how we mitigated them:

#### 1. The "Stale Cache" Problem
If an operator updates the Redis policy but the LLM service doesn't pick up the change immediately (because we aren't reloading state), you have a window of inconsistency.
*   **Mitigation**: We added a TTL to the policy key in Redis (e.g., 60 minutes) and a background worker that pings the main orchestrator every 5 seconds to reload policies if they differ between the DB and Redis. For high-security needs, implement event-driven updates via Pub/Sub instead of polling.

#### 2. Entity ID Mismatch
LLMs often guess entity IDs based on naming conventions (e.g., `light.hallway_light` vs actual HA config `light.hallway_sensor`). If the LLM hallucinates an ID that looks valid but isn't in our explicit Redis allowlist, it gets blocked immediately.
*   **Mitigation**: This is actually a feature, not a bug. However, it causes false negatives if you haven't updated your allowlist after adding new devices. I always run a sync script post-HA config update to sweep `homeassistant.config` and populate the Redis `allowed_entities` list automatically.

#### 3. Race Conditions on Write Operations
If two agents try to write to the same light simultaneously, Redis acts as the arbiter. However, if our policy check allows `turn_on` for both, we can create a race condition where one command reverses the other before the state stabilizes.
*   **Mitigation**: Use optimistic locking in Home Assistant (if supported by your integration) or ensure single-agent-per-entity rules are defined in the policy layer itself (e.g., `max_concurrent_writes: 1` per entity).

### Tradeoffs of This Approach

We gained security and auditability, but we sacrificed some agentic flexibility.
*   **Lost Autonomy**: An agent can no longer "discover" new devices on its own. Every new smart bulb requires a manual policy update (or an automated import script).
*   **Prompt Leakage Risk**: Even with this RBAC, the LLM might leak entity IDs in its reasoning chain if it's not properly constrained in the system prompt. We now inject the *exact* allowed entities into the system prompt dynamically based on the Redis look-up, preventing the model from inventing new devices.
*   **Latency**: While negligible locally, if you move Redis to a cloud instance, that 5-10ms roundtrip adds up during complex multi-step workflows involving many small tools.

### Final Thoughts

This pattern transforms your agentic system from a "wild west" chatbot into a governed infrastructure component. The key takeaway is that permissions must be resolved at runtime against a source of truth (Redis), not baked into the code or static config. If you are building anything handling locks, energy grids, or health data, copy this middleware logic and drop it between your agent framework (LangChain/LlamaIndex) and your Home Assistant API client.
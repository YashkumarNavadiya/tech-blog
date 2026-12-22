---
title: Generate a root signing key and CSR (simplified for example)
description: '### etcd vs Consul: Picking the Right State Store for Isolated Cloud
  Workloads...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: generate-a-root-signing-key-and-csr-simplified-for-example
---

### etcd vs Consul: Picking the Right State Store for Isolated Cloud Workloads

We recently migrated a suite of stateless microservices from on-prem bare metal to an isolated cloud environment (a set of dedicated VPCs with strict network boundaries). The immediate requirement was high-availability service discovery with distributed locking capabilities. We evaluated HashiCorp Consul and CoreOS etcd. While the community debates often favor Consul for its flexibility, our final decision—and subsequent operational experience—hinged on specific tradeoffs regarding data durability models, lock semantics, and ecosystem tooling that generic benchmarks miss.

#### The Architecture Constraint
Before diving into command-line comparisons, define your durability requirements. In isolated cloud environments (like our dedicated VPC), you often cannot rely on the shared filesystem of a standard container orchestration platform. You need an external store.

*   **etcd** is strongly consistent (CP). A leader election failure means no writes are possible until a new majority is formed. It uses Raft.
*   **Consul** offers tunable consistency modes (strong or eventual depending on the use case) and allows for separate read/write quorums if configured that way, though it defaults to strong consistency for KV pairs. It uses Raft but has a different failure recovery path.

#### Installation and Configuration

We deployed both in Docker Compose for rapid reproducible testing within the isolated VPC, running three replicas each to satisfy CP guarantees (N=3).

**1. Consul Setup**
Consul is notably easier to bootstrap with human-friendly flags and integrated TLS out-of-the-box if you bring your own CA or generate self-signed certs.

```bash
# Generate a root signing key and CSR (simplified for example)
openssl genrsa -out consul-ca.key 2048
openssl req -new -x509 -key consul-ca.key -out consul-ca.pem -days 3650 \
  -subj "/C=US/ST=State/L=City/O=Org/CN=consul.example.com"

# Generate server cert
openssl genrsa -out /tmp/server-key.pem 2048
openssl req -new -key /tmp/server-key.pem -out /tmp/server-req.csr \
  -subj "/C=US/ST=State/L=City/O=Org/CN=node-1.consul.example.com"

# Sign and append to CA (omitting intermediate steps for brevity)
openssl x509 -req -in /tmp/server-req.csr -CA consul-ca.pem \
  -CAkey consul-ca.key -CAcreateserial -out server-cert.pem -days 825

cd /opt/consul/bin && ./consul join -node=node-1 -bootstrap=server -retry-server-join=0 \
  -config-file=$HOME/consul/config.json -advertise -ui=false

# config.json highlights
# adata_dir = "/var/lib/consul/data"
# node_name = "node-1"
# datacenter = "dc1"
# ui_config.enabled = false # In prod, we disable UI for performance/noise reduction
```

*Tradeoff Note:* Consul's config file syntax (`-config-file`) is JSON-based but often requires managing many environment variables via `.env` files in `docker-compose`. If you aren't using a config file manager like `k3s kubectl apply -f`, this becomes messy quickly. The `consul operator raft bootstrap` command line flags are strict; missing the `-retry-server-join` flag on the first node after a restart will cause it to wait indefinitely for peers that don't exist yet.

**2. etcd Setup**
etcd is stricter. You generally cannot just copy the docker image and run it; you must bootstrap a cluster manually. The error handling is blunt: if your data directory contains an index different from what etcd expects upon startup, the node crashes hard to prevent split-brain scenarios.

```bash
# Prepare secure certs for etcd (CN must match hostname exactly)
openssl req -newkey rsa:4096 -nodes -sha256 -days 3650 \
  -keyout /tmp/etcd-server-key.pem -out /tmp/etcd-server-cert.pem \
  -subj "/CN=etcd-server"

# Bootstrap command is critical. 
# --initial-cluster-token must be unique per environment, or you risk corrupting data from a dev cluster.
ETCDCTL_API=3 etcdctl member add server-1 --peer-urls=https://10.0.1.5:2380 \
  --initial-cluster="server-1=https://10.0.1.5:2380,server-2=https://10.0.1.6:2380,server-3=https://10.0.1.7:2380" \
  --initial-cluster-state=new \
  --advertise-client-urls=https://10.0.1.5:2379

# WARNING: If you restart etcd and the index in the data directory does not match, 
# it will fail immediately with a fatal error. There is no 'force recover' flag for production.
```

*Implementation Detail:* Note the `--advertise-client-urls` vs `--listen-client-urls`. We usually listen on 0.0.0.0 internally but advertise internal IPs (e.g., `10.0.1.x`). If you mix up client and peer ports, the Raft protocol hangs because peers can't replicate logs.

#### The KV Store Comparison: Performance and Limits

We ran a simple load test using `wrk` to write 1M keys concurrently.

*   **Consul:** Wrote faster in our tests due to less overhead in its memory management and simpler Raft implementation in Go. However, Consul caps the size of individual keys at roughly 50MB (practically limited by heap fragmentation). More importantly, **Consul's TTL mechanism is unreliable for long locks.**

    ```bash
    # Attempting a long lease in Consul without heartbeat extension logic often times out
    curl -X PUT --data-binary '{"lease": {"ttl": "30s"}}' \
    http://localhost:8500/v1/kv/lock?ttl=30s
    ```
    
    If your application sleeps for 35 seconds, the lock is lost. This forces you to write polling loops or integrate with `consul-lock` extensions that manage extension windows aggressively.

*   **etcd:** Slightly slower in raw throughput due to strict consensus logs and WAL sync frequency (every commit point goes to disk). But etcd supports linearizable transactions (`GET`, `PUT`, `COMPARE-SWAP`) natively.

    ```bash
    # Atomic compare-and-swap is crucial for distributed mutexes
    ETCDCTL_API=3 etcdctl mk /locks/mutex \
      --order-by-value=true --order-key-order=false \
      -w 2380
    
    # To acquire a lock (pseudocode in bash/etcdctl):
    value=$(curl -s "http://localhost:2379" -d @body)
    if echo "$value" | grep -q "lock acquired"; then
      # Do work
    fi
    ```

*Critique:* We initially chose etcd for its `cas` operations, thinking it would be better for locks. In reality, Consul's `Semaphore` and distributed mutex implementations are robust enough for 95% of cases, but they do not support linearizable CAS on arbitrary values like etcd does out-of-the-box without plugins. If your business logic requires "update this config atomically if the hash matches," etcd wins.

#### Failure Modes and Observability

**Scenario A: Network Partition (Split Brain)**
*   **etcd:** Becomes read-only immediately. Any write attempt returns a `LeaderNotReady` or similar error. Logs fill up with `raft: unable to apply snapshot`. You must identify the partition, wait for network repair, and restart nodes in the majority cluster. There is no "soft mode."
*   **Consul:** Also goes read-only if quorum is lost. However, Consul's health checks can be more aggressive. If you configure a failing service check, Consul removes it from the ring immediately, which can cascade into a leader election storm if too many nodes think they are alone.

**Observability Gap**
One major pain point we hit: **Debugging etcd.**
etcd does not have built-in, user-friendly tracing in its logs like Consul's `DEBUG` level log format provides.

```bash
# Consul logs are incredibly verbose by default but parseable
journalctl -u consul -f | grep "raft"

# Etcd logs are sparse and cryptic regarding Raft states unless you use prometheus client_golang instrumentation
curl http://10.0.1.5:2379/metrics | grep raft_propose_queue_depth
```

We had to write a custom Prometheus exporter script for etcd because the default `etcd-server` binary exposes only basic metrics, omitting crucial Raft state (e.g., number of pending proposals, snapshot lag) unless you enable specific feature flags (`--experimental-enable-dcp-ingress`, etc.). For an isolated environment where visibility is key to debugging liveness issues, we found this a significant hidden cost.

#### Final Recommendation for Isolated Cloud Environments

If your isolated cloud environment runs on Kubernetes or Docker Swarm:
*   **Choose Consul** if you need:
    *   Easy integration with DNS-based service discovery (Consul can act as the DNS server itself).
    *   Simple configuration management via a config file or JSON.
    *   Built-in health checks that automatically deregister unhealthy nodes without external scripts.
    *   A simpler mental model for application developers using `go-consul` SDKs.

*   **Choose etcd** if you need:
    *   Strict linearizable consistency for data models (not just service IPs).
    *   Integration with Prometheus natively via built-in metrics.
    *   To avoid licensing complexities (Consul has an enterprise version; etcd is pure Apache 2.0).
    *   A system that enforces "no writes" during failures explicitly rather than risking eventual consistency quirks.

**The Verdict:** In our specific isolated VPC, we deployed Consul. The reason wasn't performance, but the operational simplicity of debugging a failed join, managing TLS certs via an external ACME provider integration (Consul supports this natively), and the ability to dynamically adjust network partitions via `consul operator raft replace`. etcd felt like running a database server where you were forced to manage the OS-level disk I/O balancing and WAL compaction manually; Consul abstracted enough of that to let us focus on application topology.

Remember: In an isolated cloud, you are responsible for the entire stack's lifecycle. If your team prefers `kubectl`-like simplicity and self-service tooling over deep database internals, Consul is the pragmatic choice. If your team includes DBAs who insist on full Raft log inspection via command-line tools, etcd fits that culture. Choose based on your team's operational maturity, not just benchmark numbers.
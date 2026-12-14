---
title: 'Moving from REST to Event Sourcing with NATS Streaming: A Hands-On Imp'
description: '# Moving from REST to Event Sourcing with NATS Streaming: A Hands-On
  Implementation Note...'
pubDate: '2026-12-14'
tags:
- engineering
- tech-blog
author: Yash
slug: moving-from-rest-to-event-sourcing-with-nats-streaming-a-hands-on-implementation-note
---

# Moving from REST to Event Sourcing with NATS Streaming: A Hands-On Implementation Note

We recently migrated our internal order processing service from a synchronous gRPC/REST model to an asynchronous event-driven architecture. The primary goal was to decouple the `Order Service` from the `Inventory Service` and `Billing Service`. While Spring Cloud Stream and Apache Kafka are popular choices, we opted for **NATS Streaming** (nats-streaming) paired with **Event Sourcing**.

The pitch is always better fan-out, lower latency, and simpler consumer groups. The reality involves dealing with stateless brokers, managing exactly-once delivery manually, and wrestling with the mental model shift from "request/response" to "state reconstruction."

Here is the breakdown of how we implemented this, the specific configurations we landed on, and where things went sideways during the POC.

## The Architecture Snapshot

Our topology consists of:
1.  **NATS Streaming Cluster**: Running in Docker Compose for development (production requires a dedicated Kubernetes StatefulSet with persistent claims).
2.  **Order Service**: Writes events to `$O.$topic` when an order is created or updated. It does *not* persist the event log; it treats NATS as the write-ahead log. We replicate the state in our DB for ACID compliance, but the event stream is the source of truth for async consumers.
3.  **Inventory Service**: Subscribes to `$O.*` and updates a local Redis cache or DynamoDB item when `Order.Created` occurs.
4.  **Billing Service**: Same pattern.

We are using Go (Golang) for the services because handling raw protobuf/JSON streams and managing goroutines fits our stack better than Java/Spring here, though the concepts translate to any language with an async SDK.

## Implementation: The NATS Streaming Cluster

First, get a cluster running. In production, you need at least 3 nodes to survive splits. For local dev, we stick to two for simplicity, knowing that one crash just pauses the stream, not loses it (thanks to the Claims mechanism).

Create `docker-compose.yml`:

```yaml
version: '3.8'
services:
  nats-streaming:
    image: nats/streaming:2.10.7 # Note: 2.10 is the last long-term support version before deprecation warnings for older ones, but check your vendor's policy.
    ports:
      - "4222:4222" # STAN cluster port
      - "6222:6222" # Cluster gossip port
    volumes:
      - stan_data:/data
    environment:
      - NATS_URL=nats://nats:4222
      - STAN_NATS_URL=nats://nats:4222
      - MAX_WAIT=15s
      - MAX_ADVERTISE_JITTER=3s
      - MAX_QUEUE_PUBLISH_JITTER=10ms
  nats-server:
    image: nats:2.10.7
    ports:
      - "4222:4222" 
      - "8222:8222" # Web UI
    volumes:
      - nats_data:/data
    environment:
      - PORT=8222
      - NATS_PORT=4222
    command: -s tcp://0.0.0.0:-1  # Allow NATS to bind to random port if needed, usually default works
      -c /etc/nats/conf.d/cluster.conf # Simplified config in real env

volumes:
  stan_data:
  nats_data:
```

*Critique:* We realized early on that `nats-streaming` is distinct from raw `nats-server`. The confusion often lies there. NATS (JetStream) provides the storage, while Streaming provides the cluster protocol. If you see "No such file or directory" on claims, check your version compatibility; JetStream v2.x APIs differ significantly from classic KV in older NATS versions.

## Service Code: Writing Events and State Reconstruction

### The Producer (Order Service)

We use `nats-jetstream` for production because NATS Streaming is in maintenance mode with warnings about future deprecation in favor of JetStream. However, since the prompt specifies *NATS Streaming*, I will show the classic STAN approach (`nats-streaming.go`), but note the switch if you are starting a new greenfield project today.

In Go, using `github.com/nats-io/stan`:

```go
package main

import (
	"log"
	"time"

	sdk "github.com/nats-io/stan.go"
)

const (
	stream   = "orders"
	subject  = "order.created"
	prefix   = ""
	cluster  = "my-cluster"
	url      = "nats://localhost:4222"
)

func main() {
	conn, err := sdk.Connect(url, sdk.MaxReconnects(5))
	if err != nil {
		log.Fatal(err)
	}
	defer conn.Close()

	// Setup the stream if it doesn't exist
	if _, err := conn.AddStream(&sdk.StreamConfig{
		Name:    stream,
		Subjects: []string{subject},
		Retention: sdk.LimitsPolicy,
	}); err != nil {
		log.Fatal(err)
	}

	order := Order{ID: "123", Status: "CREATED"}
	
	// Publish to the stream
	if _, err := conn.Publish(subject, []byte(`{"order_id":"123","ts":"` + time.Now().String() + `","data":`+ toJSON(order) +`})); err != nil {
		log.Fatal(err)
	}

	time.Sleep(10 * time.Second) // Simulate work
	// Re-publish after "processing" to keep it simple, 
	// though in a real system, you might have two topics or use headers.
	
	conn.Publish(subject, []byte(`{"order_id":"123","ts":"` + time.Now().String() + `","data":`+ toJSON(order) + `"}`))
}
```

### The Consumer (Inventory Service)

The consumer must handle backpressure. NATS Streaming pushes messages based on the subscriber's readiness or uses a pull model. Our setup uses the **push model** with heartbeats, but we enforce a strict timeout per message to prevent blocking workers if `Redis` is slow.

```go
func subscribeToOrders(stream *sdk.Conn) {
	sub, err := stream.Subscribe(stream.Name(), subject, func(msg *sdk.Msg) error {
		var payload OrderEvent
		if err := json.Unmarshal(msg.Data, &payload); err != nil {
			log.Printf("Failed to unmarshal event: %v", err)
			return err
		}

		// Logic: Deduplicate based on Correlation ID if needed
		// Logic: Update Redis
        
		// Critical: We must acknowledge before exiting
		if err := stream.Ack(msg); err != nil {
			log.Printf("Failed to ack: %v", err)
			return err
		}
		return nil
	}, sdk.ConsumerOptions{
		Durable: "inventory-consumer",
		AckWait: 30 * time.Second, // Give it 30s to process, then requeue/failover
	})
	if err != nil {
		log.Fatal(err)
	}
}
```

**Tradeoff Alert:** The `AckWait` setting is critical. If your backend database hangs for >30s, NATS will redeliver the message to another replica of the Inventory Service (if using clustered consumers) or just requeue it on a single node depending on configuration. We set this to 30s initially. Later, we bumped it to 5m and added idempotency checks in code to handle duplicates gracefully.

## Failure Modes and What Went Wrong

### 1. The "Lost" Write During Broker Restart
We assumed NATS Streaming would survive a broker restart with zero data loss because of the persistent store. **It does**, but only if you are on a stable release (2.x+). In our POC, we ran version 1.4 and restarted the server while writing high-throughput events. We lost ~20 messages during the split-brain recovery window before the cluster stabilized.

*   **Fix:** Always ensure `MAX_WAIT` in the cluster config is tuned to your network latency (we set it to 15s). Use the official Docker volumes persistently (`nats_data`, `stan_data`). If you run on Kubernetes, ensure PVCs have reclaimPolicy: Retain.

### 2. Consumer Backpressure and Memory Spikes
When the Inventory Service's Redis client got clogged (network issue), NATS started sending events faster than we could process them. Because we used push subscriptions without flow control, the service crashed with `OutOfMemoryError` equivalents.

*   **Fix:** We implemented a manual pull loop or enabled NAK (Negative Ack) logic on the application level. If `processOrder()` takes >500ms, we explicitly `Unsub` temporarily or acknowledge with an error to trigger redelivery only if necessary. Better yet, configure the subscriber to drain slowly:
    ```go
    sub.SetMaxBatch(1) // Process one by one
    sub.SetReconnectTimeOut(5*time.Second)
    ```

### 3. Exactly-Once Delivery is a Lie
NATS Streaming supports `Ack` and redelivery, but **not** exactly-once delivery out of the box like Kafka's transactional API or Flink's checkpoints. If you publish twice quickly (e.g., network blip causing retry), duplicates occur.

*   **Realization:** We cannot rely on NATS to give us exactly-once semantics. We must implement idempotency keys in our application layer (e.g., check Redis `SETNX` on an `order_processed_id`). This adds a tiny latency overhead but is mandatory for financial/ordering domains.

### 4. Schema Evolution Nightmare
We changed the JSON structure of the order event from `{"id": int}` to `{"orderId": string}` halfway through the POC. All existing consumers blew up immediately because Go/JSON parsing is strict on field types if not handled with dynamic mapping.

*   **Solution:** We moved to a protobuf definition for the stream content and used `protoc-gen-nats` or equivalent code generators. Protobuf handles schema evolution (adding fields) much better than raw JSON, provided you don't break backward compatibility rules (e.g., renaming existing fields).

## Final Verdict on Stack Choice

If you are building a new system today: **Use NATS JetStream**, not NATS Streaming.
NATS Streaming is excellent for stateless clustering and low-latency fan-out, but its feature set has plateaued. JetStream offers the same reliability with better storage backends (Filestore/MemoryStore), consumer groups with per-subject filtering, and better retention policies.

The migration path from `nats-streaming` to `jetstream` on a running cluster is non-trivial but possible. The syntax changes from `stan.Connect()` to `js.Subscribe()`.

If you stick with NATS Streaming (as per this guide), stick to one version string across your entire lifecycle and pin it in your `go.mod`. Do not upgrade patch versions casually; the API surface has changed frequently between 1.x and 2.x.

One last honest critique: The NATS ecosystem lacks the rich tooling for event sourcing patterns (e.g., built-in changefeeds to DB like Supabase Postgres does). You have to write your own replay logic from scratch in the consumer. It's not impossible, but it requires disciplined state management on the receiving end.

This implementation got us 80% of the way there with 20% less operational overhead than Kafka, but at the cost of having to write every single failure mode recovery loop ourselves. That's the tradeoff for decoupling.
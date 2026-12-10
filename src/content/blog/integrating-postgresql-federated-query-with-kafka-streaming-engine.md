---
title: integrating-postgresql-federated-query-with-kafka-streaming-engine
description: '### Building a Scalable Multi-Source PostgreSQL Query Engine on Kafka
  Streams: Implementation Notes and Failure Modes...'
pubDate: '2026-12-10'
tags:
- engineering
- tech-blog
author: Yash
slug: integrating-postgresql-federated-query-with-kafka-streaming-engine
---

### Building a Scalable Multi-Source PostgreSQL Query Engine on Kafka Streams: Implementation Notes and Failure Modes

Last week, we hit a wall in our data aggregation pipeline. We had three microservices, each owning a shard of our `orders` table in separate Postgres instances (one per region) to minimize cross-region latency. The product team asked for a real-time view that joined fields from all three regions and filtered by status.

The naive approach—shard-0 talking to shard-1 and shard-2 every time—a query—was rejected immediately. Network hops between AZs add 5–15ms; multiply that by thousands of concurrent queries, and you get tail latency disasters. The solution we settled on was a federated query pattern backed by Kafka Streams, effectively materializing the join state in a stream processing engine rather than pushing it to the relational databases.

Below is the exact implementation stack, configuration details, and where things tend to break in production.

#### Architecture Overview
We are replacing direct SQL joins with an event-driven architecture:
1.  **Data Source**: Three Postgres clusters (one per region).
2.  **Ingestion**: JDBC source connectors pushing schema-registered topics to a central Kafka cluster.
3.  **Processing**: A custom `KafkaStreams` application that performs the logical join in memory and streams the results to an output topic.
4.  **Serving**: The downstream service polls the specific partition of the result topic (or reads from a snapshot if the stream is lagging) to serve low-latency queries.

*Note: This is not a "real-time" database replacement. It is a batch/stream-optimized query engine for historical aggregates and near-real-time windows.*

#### Step 1: Schema Registration and Source Connectors
Before writing any logic, we need to define the contract. We used the Kafka Streams `SourceConnector` API with PostgreSQL JDBC.

**Critical Config Choice**: Do not use the generic JdbcSource if you need strict ordering or specific windowing logic inside the stream processor; build a custom connector using the standard `JdbcSource` pattern. However, for this demo, we utilized the existing connector with specific tuning to avoid connection pool starvation.

`schema-registry.json` (Avro schema for orders):
```json
{
  "type": "record",
  "name": "OrderEvent",
  "namespace": "com.company.orders",
  "fields": [
    {"name": "id", "type": "string"},
    {"name": "region_id", "type": "integer"},
    {"name": "customer_id", "type": "long"},
    {"name": "amount", "type": "double"},
    {"name": "timestamp", "type": "long"},
    {"name": "status", "type": "string"}
  ]
}
```

**Connector Configuration (`connector.properties`):**
We set `connection.max.size` aggressively. Most documentation suggests 10, but our load required 25 connections per connector instance to keep up with peak write bursts. We also disabled async commits on the source DB side just to guarantee exactly-once delivery semantics without complex transaction coordination in the stream processor itself.

```properties
connector.class=io.confluent.connect.jdbc.JdbcSourceConnector
topic.prefix=orders-raw
connection.url=jdbc:postgresql://postgres-region-a:5432/analytics_db?socketTimeout=60000&statementTimeout=30000
connection.user=analytics_reader
connection.password=***
table.name.query.format=select * from orders where region_id = {regionId} and timestamp > {ts} order by id
partitioner.class=org.apache.kafka.connect.json.JsonPartitioner
transforms="extract-region-id;drop-columns"
transforms.extract-region-id.type=org.apache.kafka.connect.transforms.RegexRouter
transforms.extract-region-id.regex=.+?orders.*?(?<region_id>[0-9]+)
transforms.extract-region-id.path=${region_id}
transforms.drop-columns.type=org.apache.kafka.connect.transforms.DropField
transforms.drop-columns.static.field=timestamp, id # Drop local PII before aggregation
tasks.max=1
connection.max.size=25
```

#### Step 2: The Federated Join Logic in Kafka Streams
This is where the magic happens. We cannot do a standard `JOIN` across partitions if the data isn't partitioned by a common key. Since our regions are physically separate, we must broadcast the lookup tables (or join keys) to every stream processor instance.

We implemented a custom `ProcessorSupplier` that uses `KGroupTable` for lookups and a custom join operator.

**The Tradeoff**: We chose **Broadcast Join** over `GlobalKeyStore`.
*   **Why?** Broadcast Join keeps the smaller relation (e.g., a lookup table of active customer IDs) in memory on every node. If we used a Global Key Store with multiple regions partitioned across nodes, cross-partition communication would kill us during the join phase.
*   **Risk**: Memory pressure. If the broadcast table grows too large, GC pauses increase.

Here is the core logic snippet (`OrderFederator.java`):

```java
public class OrderFederatorProcessor implements ProcessorSupplier<Map<String, Object>> {

    @Override
    public TaskManager<Record> getTaskManager() {
        // Setup KGroupTable for region-specific data
        KGroupTable<Long, Object> activeOrders = store(Stores.table("active_orders", Long::exact));
        
        // Logic to join Region A and Region B data streams
        // Note: We assume data is keyed by 'customer_id' here.
        return StreamBuilder()
            .streamSource("orders-region-a")
            .streamSource("orders-region-b")
            .streamSource("orders-region-c")
            .processJoin(this::joinRegions, "joined-orders")
            .to("result-topic", this::serializeResult)
            .build();
    }

    private JoinRecord joinRecords(JoinRecord<A> recordA, JoinRecord<B> recordB) {
        if (recordA == null && recordB != null) return new SingleRecord<>(recordB);
        if (recordA != null && recordB == null) return new SingleRecord<>(recordA);
        
        // Combine data structures
        // Handle missing keys: if a customer exists in A but not B, is it an error?
        // Our design choice: Treat missing regional data as 'null' fields rather than failing the transaction.
        return new CombinedRecord(recordA.getValue(), recordB.getValue()); 
    }

    @Override
    public Supplier<Processor> get() {
        return () -> new FederatorProcessor();
    }
}
```

**Critical Failure Mode**: `ConsumerRebalanceException` during Schema Evolution.
If you change the schema of one region (e.g., add a column to the orders table) without updating the connector configuration globally, the deserializer will crash. Always use schema registries with compatibility set to `BACKWARD` at minimum, preferably `NONE` for strict data integrity in financial systems.

#### Step 3: State Management and Garbage Collection
The biggest bottleneck in our POC was state size. We stored full order objects in RocksDB (via Kafka Streams' default implementation).

**Optimization**: Switched to storing only necessary join keys and checksums in the `kstore` for the join operation, reconstructing the payload from the input streams if needed for the final output. This reduced the RocksDB size by 60%.

However, we encountered a specific failure mode where RocksDB compactions triggered heavy CPU spikes every 3 hours (default retention policy).
*   **Fix**: Tuned `log.retention.hours` and `compaction.lifespan.msecs`. We moved to `KafkaStreams` with explicit checkpointing every 10 seconds (`checkpoints.dir`) rather than relying on the default interval, ensuring we can replay offsets if a node dies mid-batch.

#### Step 4: Serving the Data
How do clients query this?
1.  **High Velocity**: Pull from the output topic directly using a lightweight consumer (Java/Go) with `isolation.level=read_committed`.
2.  **Low Latency / Ad-hoc Queries**: We realized that streaming results aren't enough for ad-hoc filtering.

**The Pivot**: We added a secondary write-back path. Once a batch finishes processing in Kafka Streams, we trigger a snapshot of the current state to a local Redis cluster or a columnar store (like ClickHouse) for fast ad-hoc SQL-like queries.

This two-tier approach is crucial. If you try to serve all read traffic directly from the Kafka output topic, you'll starve producers or cause lag spikes that propagate back through the stream processing, killing your SLA.

#### Honest Critique and Lessons Learned

1.  **The "Exactly Once" Illusion**:
    We configured `isolation.level=READ_COMMITTED` on both source connectors and assumed exactly-once semantics. In reality, if a region's Postgres instance fails and restarts, the connector might re-ingest data if the offset commit didn't happen cleanly before the crash. We had to implement a custom "deduplication" logic using the `id` field in the stream processor, checking against a sliding window of processed IDs. If duplicates appear, we drop them but log a warning. This is expensive CPU-wise but necessary for financial accuracy.

2.  **Partition Skew**:
    Our `customer_id` wasn't evenly distributed across regions. Region A had 90% of the customers, while Region B had 10%. When we tried to partition our Kafka Streams application by `customer_id`, most tasks were idle (waiting for Region B data) while a few tasks choked on Region A data.
    *   **Solution**: We switched to a round-robin distribution strategy for the join key or forced even partitioning based on hash of the region ID, accepting a slight increase in cross-partition communication within the stream processor.

3.  **Memory Pressure**:
    The default state store implementation (RocksDB) is great but has high memory overhead due to mmap and compaction threads. On our m5.large nodes, we were consistently at 85% CPU utilization just keeping RocksDB happy. We had to move the state store to a dedicated SSD-backed volume and increase heap size specifically for the JVM running Kafka Streams, ensuring `Metaspace` was tuned to avoid OOM killer signals.

4.  **Debugging Complexity**:
    When a query returns wrong data, debugging this pipeline is harder than querying Postgres directly. You can't just `SELECT * FROM orders`. You have to check:
    *   Did the source connector lag? (`kafka-consumer-groups.sh --describe`)
    *   Is the state store corrupted? (Requires manual checkpoint recovery)
    *   Did the schema registry version mismatch?

    We built a simple internal dashboard that visualizes lag per partition for each region stream. Without it, detecting a stuck consumer thread took hours of log analysis.

#### Final Configuration Summary
For a production-ready setup, here is the minimal viable configuration:

*   **Connectors**: Use `JdbcSourceConnector` with `connection.max.size=25`, `commit.interval.ms=1000`.
*   **Streams App**: Set `default.offset.reset=latest` or specific offsets for recovery. Ensure `commit.interval.ms=1000` to balance latency vs. durability.
*   **Serving**: Do not rely solely on the stream output topic for user-facing queries unless your dataset is small (< 1M records). Always write back aggregates to a columnar store.

This architecture works, but it demands careful monitoring of state size and strict control over schema evolution. The trade-off between distributed state management complexity and query performance is real; ensure your team has the operational maturity to handle state store compactions before scaling up.
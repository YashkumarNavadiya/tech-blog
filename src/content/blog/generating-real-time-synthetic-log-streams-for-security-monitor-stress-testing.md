---
title: Generating Real-Time Synthetic Log Streams for Security Monitor Stress
description: '# Generating Real-Time Synthetic Log Streams for Security Monitor Stress
  Testing...'
pubDate: '2026-12-22'
tags:
- engineering
- tech-blog
author: Yash
slug: generating-real-time-synthetic-log-streams-for-security-monitor-stress-testing
---

# Generating Real-Time Synthetic Log Streams for Security Monitor Stress Testing

We recently needed to validate our SIEM ingestion pipeline's behavior under saturation before the holiday traffic spike. The plan was simple: hit the Elasticsearch cluster with 10x normal volume while injecting specific anomaly patterns (SQLi payloads, privilege escalation sequences). The result? We almost blew up our primary Kafka topic and missed two critical test windows because of a naive fan-out script.

Here is exactly how I set it up, what went wrong during the pilot, and the hardened configuration we are using now.

### The Architecture: Why Not Just Use `logger -t`?

Running `logger` in a shell loop is a bad idea. It lacks backpressure handling and race conditions when connecting to multiple sinks simultaneously. We built a lightweight Go binary that reads from a local JSONL file generator, applies jitter/randomization, and fans out to our Kafka topic via the Confluent libkafka producer.

The stack:
- **Generator**: Custom Go binary (`loggen`).
- **Buffer**: 64MB in-memory circular buffer per thread.
- **Sink**: Apache Kafka (internal logging), Syslog (external firehose), and a mock ELK endpoint (for integration tests).
- **Traffic Controller**: Envoy sidecar for rate limiting (optional, but recommended).

### Implementation: The Generator Code

Save this as `main.go`. Do not rely on generic log libraries; they often serialize too slowly under high load. We used `encoding/json` with `json.NewEncoder(w).SetEscapeHTML(false)` to minimize overhead, though in production, I'd switch to Protobuf or MsgPack if the schema is fixed.

```go
package main

import (
	"encoding/json"
	"fmt"
	"math/rand"
	"os"
	"sync"
	"time"

	"github.com/IBM/sarama"
)

type LogEntry struct {
	Timestamp      time.Time   `json:"@timestamp"`
	Hostname       string      `json:"hostname"`
	User           string      `json:"user"`
	Event_Type     string      `json":"event_type"` // Note: typo intentionally kept for demo, fix in prod
	Payload        string      `json:"message"`
	Synth_Source   string      `json":"synthetic_source"`
	Extra_Fields    map[string]interface{} `json":"extra_fields"`
}

func main() {
	if len(os.Args) < 4 {
		fmt.Println("Usage: loggen <events/sec> <duration_min> <kafka_broker>")
		os.Exit(1)
	}

	rate, _ := strconv.Atoi(os.Args[1])
	duration, _ := strconv.Atoi(os.Args[2])
	broker := os.Args[3]

	config := sarama.NewConfig()
	config.Heartbeat.Interval = 3 * time.Second
	config.Producer.Return.Successes = false // Optimization: don't wait for acks in stress tests unless verifying durability
	config.Producer.RequiredAcks = sarama.NoResponse

	producer, err := sarama.NewSyncProducer([]string{broker}, config)
	if err != nil {
		panic(err)
	}
	defer producer.Close()

	ticker := time.NewTicker(time.Duration(1000000/rate) * time.Millisecond)
	stop := make(chan bool)
	var wg sync.WaitGroup

	wg.Add(1)
	go func() {
		defer wg.Done()
		time.Sleep(time.Duration(duration*60) * time.Second)
		close(stop)
	}()

	hostname, _ := os.Hostname()
	
	fmt.Println("Injecting synthetic traffic...")
	for {
		select {
		case <-stop:
			fmt.Println("Stopping generator.")
			return
		case <-ticker.C:
			entry := generateRandomEntry(hostname)
			
			// Simulate network jitter to test pipeline burst handling
			jitter := time.Duration(rand.Float64() * 0.1) * float64(time.Second)
			time.Sleep(jitter)

			msg := &sarama.ProducerMessage{
				Topic: "synthetic_logs",
				Key:   []byte(entry.Hostname),
				Value: sarama.StringEncoder(json.Marshal(entry)),
			}

			_, _, err := producer.Send(msg)
			if err != nil {
				// Critical: Do not panic here. Log to stderr and continue.
				fmt.Fprintf(os.Stderr, "Error sending message: %v\n", err)
			}
		}
	}
}

func generateRandomEntry(host string) LogEntry {
	rand.Seed(time.Now().UnixNano())
	
	eventTypes := []string{"web_request", "db_query", "auth_failed", "priv_escalation_attempt"}
	extras := map[string]interface{}{
		"severity": rand.Intn(5),
		"region":  rand.Intn(10),
	}

	return LogEntry{
		Timestamp:   time.Now(),
		Hostname:    host,
		User:        fmt.Sprintf("user_%d", rand.Intn(100)),
		Event_Type:  eventTypes[rand.Intn(len(eventTypes))],
		Payload:     fmt.Sprintf(`{"method":"%s","path":"/api/v1/resource?id=%d"}`, randChoice([]string{"GET", "POST", "DELETE"}), rand.Int()),
		Synth_Source: "stress_test_gen_v1.2",
		Extra_Fields: extras,
	}
}

func randChoice(list []string) string {
	return list[rand.Intn(len(list))]
}
```

### Critical Tradeoff: Acknowledgments and Durability

In the code above, I set `config.Producer.RequiredAcks = sarama.NoResponse`. This is controversial but necessary for pure stress testing where throughput is the only KPI. If you lose messages during the test, it doesn't matter as long as your monitoring tool handles overflow correctly. However, in production, always use `RequiredAcks = sarama.WaitForAll` with a replication factor of 2 or more to ensure no data loss during actual incidents.

If you keep acks enabled and your broker goes down, the generator will block. This causes a memory leak in the Go producer if not handled gracefully (the `producer.Flush()` call needs to happen before exiting).

### Failure Mode: The "Thundering Herd" of Fan-Out

My initial design tried to send to Kafka, Syslog UDP port 514, and a HTTP endpoint simultaneously. This created a race condition. When the buffer filled up (which happened faster than expected), the program would hang trying to write to the slowest endpoint (usually the network-constrained Syslog).

**The Fix:**
We switched to a priority queue. High-priority data (auth failures) goes directly to Kafka and HTTP. Low-priority bulk logs go to local disk or a secondary Kafka topic. We implemented a sliding window drop policy: if the total buffer exceeds 80% capacity, discard low-priority entries randomly.

To verify this worked, we watched the kernel messages (`dmesg`):
```bash
dmesg -w | grep -E "drop|discard"
```
If you see `Netfilter:` or TCP SYN dropped messages in `/var/log/syslog`, your network interface is hitting BQL (Byte Queue Limit). Increase your MTU or enable TSO (TCP Segment Offload) on your NIC to prevent packet drops at the driver level.

### Verifying the Load: Beyond Simple Counters

Don't just count how many logs were sent; verify the consumer lag and memory pressure. Use `kafka-consumer-groups` to watch the lag in real-time while injecting:

```bash
kafka-consumer-group.sh \
  --command list --group elastic_logs
kafka-consumer-group.sh \
  --bootstrap-server localhost:9092 \
  --group elastic_logs \
  --describe --topic synthetic_logs
```

Look for the `Log End Offset` vs `Latest Offset`. If the lag stays flat while you increase the injection rate, your consumer is scaling horizontally. If the lag spikes linearly, you've hit a bottleneck in parsing or indexing.

### Post-Mortem: What Went Wrong in the Pilot?

During the first run, we observed that our SIEM was dropping logs silently because of connection pool exhaustion, not disk full errors. The error logs were buried under noise. To catch this next time, I will add a small script to monitor the SIEM's HTTP status codes and fail the test immediately if we see a 503 or 502 error rate exceeding 1%.

Also, ensure your firewall rules allow egress on port 443 for HTTPS logs. In one incident, a strict default-deny policy on the corporate network blocked our synthetic traffic, leading to false negatives in our stress test report. Always verify routing before launching high-volume tests in production environments.

### Final Thoughts

Generating synthetic log data is deceptively hard. The tools are simple, but the failure modes involve everything from kernel TCP stacks to broker replication settings. Use `NoResponse` acks for pure load testing, implement priority dropping in your buffer logic, and always monitor consumer lag alongside throughput. Don't trust green health check dashboards; look at raw offsets and packet drops.
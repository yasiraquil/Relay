# Relay

A webhook can reach its destination even when the sender times out. Relay separates event acceptance from delivery and gives receivers a stable way to recognize retries.

## Delivery contract

~~~http
POST /events HTTP/1.1
Content-Type: application/json
Idempotency-Key: evt_001

{"id":"evt_001","type":"research.completed","data":{"report_id":"r_001"}}
~~~

A successful response means the event is durable. Each subscriber has a separate delivery ID. Attempts for that subscriber reuse the same ID, even when a worker crashes.

## Architecture

1. The Node.js API writes the event and outbox record in one PostgreSQL transaction. A unique key scoped to the producer handles repeat submissions.
2. An outbox publisher sends work to RabbitMQ and records publication after broker confirmation. A crash between these steps can cause redelivery.
3. Workers sign the payload and timestamp with HMAC, call the destination and record each attempt. Receivers verify the signature and deduplicate by delivery ID before applying side effects.
4. Timeouts and transient errors trigger exponential backoff with jitter. Exhausted deliveries enter a dead-letter queue for inspection and replay.

## Failure cases

| Fault | Expected behavior |
| --- | --- |
| Broker unavailable during ingestion | The committed outbox record remains eligible for publication. |
| Worker crashes after the receiver commits | A retry carries the same delivery ID. A receiver that stores the ID and side effect atomically applies it once. |
| One destination repeatedly returns 503 | Other subscribers proceed independently. The failed delivery retains its attempt history. |

Delivery is **at least once**. Acknowledgments alone cannot guarantee that an external side effect happens exactly once.

## Observability

Track the oldest unsent outbox record, queue depth, delivery latency, retry rate and dead-letter volume with Prometheus and Grafana. Compare outbox age with queue depth to distinguish publisher stalls from slow workers.

**Technologies** · TypeScript, Node.js, PostgreSQL, RabbitMQ, Docker, Prometheus, Grafana

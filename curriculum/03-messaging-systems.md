# 03 — Messaging Systems

## Dependency
02-concurrency (idempotency, retry logic)

## Goal
Develop the ability to reason about async communication, delivery guarantees, and the failure modes they introduce.

---

## Topics

### Why Async Messaging

- Synchronous call: caller blocks, tight coupling, failure propagates immediately
- Queue: caller continues, consumer processes independently
- Key benefits: decoupling, load leveling, failure isolation, retry without caller involvement

### Message Delivery Semantics

#### At-Most-Once
- Fire and forget
- May lose messages
- Use only when loss is acceptable (metrics, non-critical events)

#### At-Least-Once
- Message delivered until acknowledged
- May deliver duplicates on retry
- Consumer MUST be idempotent

#### Exactly-Once
- The hardest guarantee
- Usually approximated via idempotent consumers + deduplication
- True exactly-once is possible in some systems (Kafka transactions) but comes with significant cost

### Idempotency
- An operation that produces the same result no matter how many times it's applied
- Critical for at-least-once consumers
- Implementation: idempotency key stored in database, checked before processing

### Message Ordering
- Most queues don't guarantee global ordering
- Kafka: ordering per partition
- Why ordering is hard at scale
- When you actually need ordering vs when you think you do

### Dead Letter Queues
- What happens to messages that fail repeatedly
- Why DLQs are critical for production systems
- How to monitor and replay from a DLQ

### The Transactional Outbox Pattern
- Problem: update database AND publish event — what if one fails?
- Solution: write the event to a database table in the same transaction, then publish asynchronously
- Tradeoffs: added complexity, eventual consistency in event publishing

---

## Teaching Sequence

Start here:
```
A service updates a database row and then publishes an event to a queue.

The database write succeeds.
The event publish fails.

What is the system state?
Who is affected?
How do you fix it?
```

Let them reason through the dual-write problem before introducing the outbox pattern.

---

## Failure Modes to Cover

- Consumer crash after receive, before ack (message reprocessed)
- Duplicate event processed twice (non-idempotent consumer)
- Poison message causing repeated DLQ routing
- Queue backup causing producer to slow (backpressure)
- Event published but DB rolled back (reverse of outbox problem)

---

## Interview vs Production

**Interview:** Describe a pub/sub system, mention Kafka, talk about consumer groups.

**Production:** The hard part isn't the queue. It's the idempotency, the DLQ strategy, the schema evolution, the monitoring, and the replay story when something goes wrong at 2am.

---

## Practice Exercise

```
An order service places an order in the database and publishes an OrderPlaced event.
A fulfillment service consumes the event and reserves inventory.
An email service consumes the event and sends a confirmation email.

Design the failure handling for:
1. Email service crashes after receiving but before sending
2. Fulfillment service processes the same event twice
3. The order service database write succeeds but the event never gets published
4. The email service DLQ fills up

For each: what is the user impact? How do you detect it? How do you recover?
```

# 04 — Distributed Reliability

## Dependency
03-messaging-systems (idempotency, at-least-once delivery)

## Goal
Develop the ability to design systems that fail gracefully, recover predictably, and degrade without cascading.

---

## Topics

### Why Distributed Systems Fail Differently

- In a single process, failures are binary (crash or not)
- In distributed systems, failures are partial, ambiguous, and time-delayed
- A service can appear up while being functionally broken
- Networks can be slow, lossy, or asymmetrically partitioned

### Idempotency at the Service Level

- Idempotency keys in API requests
- How to implement: store key + result, return cached result on retry
- Scope: the key must be tied to the intent, not just the payload

### Retry Strategies

- Fixed interval: simple, can overwhelm a recovering service
- Exponential backoff: reduces load during recovery
- Jitter: prevents thundering herd (all clients retrying at the same time)
- When NOT to retry: non-idempotent operations, already-degraded dependencies

### Circuit Breakers

- Problem: retrying a failing dependency makes it worse
- Solution: track failure rate, open circuit above threshold, stop sending requests
- States: Closed → Open → Half-Open
- Tradeoff: adds latency to failure detection, requires tuning thresholds

### Timeouts

- Every network call needs a timeout
- No timeout = thread pool exhaustion = full service failure
- Choosing timeout values: P99 latency of the dependency + buffer
- Cascading timeouts: downstream slow → upstream threads blocked → upstream fails

### Bulkheads

- Isolate resources so one failure domain doesn't take down others
- Example: separate thread pools for different downstream services
- Prevents a slow payment service from blocking all order service threads

### Saga Pattern

- Problem: distributed transactions across services without a 2PC coordinator
- Solution: sequence of local transactions with compensating transactions on failure
- Choreography vs Orchestration sagas
- Tradeoff: eventual consistency, complex rollback logic

---

## Teaching Sequence

Start here:
```
Service A calls Service B. Service B starts responding slowly.

What happens to Service A?
What happens to the users of Service A?
How does this escalate?
```

Use their answer to reveal cascading failure before introducing circuit breakers and bulkheads.

---

## Failure Modes to Cover

- Thread pool exhaustion from slow downstream
- Retry storm overwhelming a recovering service
- Circuit breaker misconfigured — opens too aggressively or never opens
- Saga compensation failing (now you have partial rollback)
- Idempotency key expiry causing duplicate processing

---

## Interview vs Production

**Interview:** "Use circuit breakers and retries" is a complete answer in most interviews.

**Production:** Circuit breaker thresholds, timeout values, and retry budgets all need to be tuned to real traffic. Defaults from libraries are almost never right. You need SLO data to configure them.

---

## Practice Exercise

```
A checkout service calls three downstream services: inventory, payment, shipping.

Design the reliability story for this flow:

1. What happens if inventory is slow but not down?
2. What happens if payment succeeds but shipping fails?
3. How do you roll back a completed payment if the order ultimately fails?
4. How do you ensure the user isn't charged twice on retry?
5. How would you detect that this system is degraded before users report it?
```

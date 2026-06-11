# Baseline Assessment Questions

Use 2–3 of these per domain based on the user's stated goal. Do not run all of them.

The purpose is calibration, not testing. Ask conversationally.

---

## Backend Fundamentals

```
Walk me through what happens when you type google.com into your browser.
```

Strong answer includes: DNS resolution, TCP handshake, TLS, HTTP request/response, rendering pipeline.

Gaps to watch for: No mention of DNS, no mention of TLS, stops at "sends a request".

---

## Databases

```
How does an index improve query performance?
```

Strong answer includes: B-tree structure, reduced scan, trade-off with write performance and storage.

Gaps to watch for: "It makes it faster" with no mechanism. No mention of write overhead.

---

```
What is the difference between a clustered and a non-clustered index?
```

Strong answer includes: Clustered index determines physical row order (one per table). Non-clustered has a separate structure with pointers.

---

## Concurrency

```
How would you prevent two users from booking the same seat?
```

Strong answer includes: Pessimistic vs optimistic locking, SELECT FOR UPDATE, compare-and-swap, idempotency.

Gaps to watch for: "Use a transaction" without explaining what isolation level or locking mechanism.

---

```
What is the difference between a mutex and a semaphore?
```

Strong answer includes: Mutex = binary ownership lock. Semaphore = counter-based, allows N concurrent holders.

---

## Messaging Systems

```
Why would you use a queue instead of synchronous communication?
```

Strong answer includes: Decoupling, load leveling, retry handling, failure isolation, backpressure.

Gaps to watch for: "It's async" with no deeper reasoning.

---

```
What happens if a consumer crashes after receiving a message but before processing it?
```

Strong answer includes: At-least-once delivery, acknowledgement, idempotency requirement, dead letter queue.

---

## Distributed Systems

```
What happens if a service times out after sending a payment request?
```

Strong answer includes: Ambiguous outcome (may have succeeded or failed), need for idempotency key, retry with same key, reconciliation.

Gaps to watch for: "Retry it" without addressing double-charge risk.

---

```
What is the CAP theorem and when does it apply?
```

Strong answer includes: Consistency, Availability, Partition Tolerance — can only guarantee 2 during a network partition. Real systems choose CP or AP.

Gaps to watch for: Reciting the acronym without being able to apply it to a real scenario.

---

## System Design

```
Design a URL shortener at a high level.
```

Strong answer includes: Hash generation, collision handling, database choice, read-heavy optimization, caching, redirect mechanics, scale considerations.

Gaps to watch for: Jumps to "use Redis" or "use Cassandra" without explaining why. No discussion of read vs write ratio.

---

```
How would you design a rate limiter?
```

Strong answer includes: Token bucket or sliding window algorithm, distributed state problem, Redis + Lua for atomicity, trade-off between precision and performance.

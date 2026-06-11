# 08 — System Design

## Dependency
01 through 07 (all prior concepts apply here)

## Goal
Develop a structured, first-principles approach to designing systems under real constraints — not just naming components.

---

## Topics

### The System Design Process

A repeatable framework for approaching any design problem:

1. **Clarify requirements** — functional and non-functional
2. **Estimate scale** — users, requests per second, storage, bandwidth
3. **Define the API** — what does the system expose?
4. **Design the data model** — what are the entities, relationships, access patterns?
5. **High-level architecture** — components and how they interact
6. **Deep dive** — go deep on the hardest parts
7. **Failure handling** — what breaks, how do you recover?
8. **Operational considerations** — monitoring, deployment, scaling

### Requirements Clarification

Non-functional requirements matter more than most engineers realize:

- Read/write ratio (determines caching and replication strategy)
- Consistency requirements (can users see stale data?)
- Availability SLA (what's the tolerated downtime?)
- Latency target (P99 response time)
- Scale (DAU, requests/sec, data volume)
- Durability (what's the cost of data loss?)

### Back-of-Envelope Estimation

Key numbers to internalize:

| Operation | Approximate Latency |
|-----------|-------------------|
| L1 cache | 1 ns |
| RAM access | 100 ns |
| SSD read | 100 µs |
| Network round trip (same DC) | 500 µs |
| Network round trip (cross-region) | 150 ms |
| HDD seek | 10 ms |

Common scale assumptions:
- 1M DAU × 10 requests/day = ~115 RPS
- 1 KB per request × 100M requests/day = ~1 TB/day

### Common System Design Patterns

#### Read-Heavy Systems
- Cache aggressively (Redis, CDN)
- Read replicas
- Denormalization for query performance

#### Write-Heavy Systems
- Write-ahead log
- Async processing via queues
- Batch writes

#### Fan-Out Systems (social feeds, notifications)
- Fan-out on write: precompute feeds at write time (fast reads, expensive writes)
- Fan-out on read: compute feed at read time (cheap writes, slow reads)
- Hybrid: fan-out on write for active users, fan-out on read for celebrities

#### Rate Limiting
- Token bucket: allows bursts, smooth long-term rate
- Sliding window: more precise, higher memory cost
- Distributed rate limiting: Redis + Lua for atomic operations

---

## Teaching Sequence

Do NOT open with a design. Open with constraints.

```
Before we design anything: what do we know about the system?

How many users?
How many requests per second?
What's the read/write ratio?
What happens if the system is unavailable for 1 minute?
What happens if we serve stale data?
```

Use the requirements to drive design decisions. Every component choice must be justified by a constraint.

---

## Failure Modes to Cover

- Single point of failure in the critical path (no redundancy)
- Cache invalidation bug causing stale data indefinitely
- Hot partition under celebrity/viral traffic
- Database becoming a bottleneck because caching wasn't considered
- Fan-out storm when a user with 10M followers posts

---

## Interview vs Production

**Interview:** Draw boxes, name technologies, discuss tradeoffs. Interviewers want to see structure and depth, not a perfect design.

**Production:** The design is just the beginning. The hard part is the operational story: how do you deploy it, migrate data to it, monitor it, and evolve it over time without downtime?

---

## Practice Exercises

### Beginner
```
Design a URL shortener.
Scale: 100M URLs total, 10M redirects per day.
```

### Intermediate
```
Design a notification system for a social platform.
Scale: 500M users, 1B notifications per day.
Constraint: notifications must be delivered within 30 seconds.
```

### Advanced
```
Design a distributed rate limiter as a service.
Requirements: accurate to within 1%, works across 100 application servers,
handles 500K requests/sec, adds less than 1ms of latency.
```

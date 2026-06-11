# 02 — Concurrency

## Dependency
01-backend-foundations (transactions, isolation levels)

## Goal
Develop the ability to identify, reason about, and prevent race conditions in real systems.

---

## Topics

### What Is a Race Condition
- Two operations interleave in a way that produces incorrect results
- Why they're hard to reproduce in testing
- Why they're common in distributed systems

### Locking Strategies

#### Pessimistic Locking
- Acquire the lock before reading
- `SELECT FOR UPDATE`
- Prevents conflicts by serializing access
- Tradeoff: reduced throughput, risk of deadlock

#### Optimistic Locking
- Read, compute, write — check for conflict at write time
- Version columns / compare-and-swap
- Tradeoff: wasted work on conflict, requires retry logic
- When to choose optimistic over pessimistic

### Deadlocks
- Two transactions each waiting for the other to release a lock
- Detection vs prevention
- Retry strategies after deadlock

### Database-Level Concurrency Control
- MVCC (Multi-Version Concurrency Control)
- How Postgres handles concurrent reads without blocking writes
- Snapshot isolation

### Distributed Locking
- Why a single database lock doesn't work across services
- Redis SET NX EX as a distributed lock
- The Redlock algorithm and its controversies
- Why distributed locks are hard to get right

---

## Teaching Sequence

Start here:
```
Two users try to book the last available seat on a flight at the same time.
Both read "1 seat available." Both attempt to book.

What happens?
```

Let the user reason through it. Only introduce locking after they've articulated the race.

---

## Failure Modes to Cover

- Double booking (missing lock)
- Lock held too long (performance degradation)
- Lock released by wrong owner (missing ownership check in Redis)
- Clock skew invalidating distributed lock TTLs
- Deadlock from inconsistent lock acquisition order

---

## Interview vs Production

**Interview:** "Use optimistic locking with a version column" is a clean, expected answer.

**Production:** Optimistic locking generates retry storms under high contention. Measure your conflict rate before choosing. Also — version columns don't help across services.

---

## Practice Exercise

```
A payment service deducts from an account balance.
Two requests arrive simultaneously: both read balance = $100.
Both try to deduct $80.

1. What happens without any concurrency control?
2. How does pessimistic locking fix it?
3. How does optimistic locking fix it?
4. What are the tradeoffs between the two in a high-traffic payment system?
5. How would you handle the case where the lock is held by a crashed service?
```

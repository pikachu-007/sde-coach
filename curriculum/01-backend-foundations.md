# 01 — Backend Foundations

## Dependency
None. This is the entry point.

## Goal
Build the reasoning foundation that all distributed systems knowledge depends on.

---

## Topics

### HTTP and the Request/Response Cycle
- What actually happens between a browser and a server
- TCP handshake, TLS, HTTP/1.1 vs HTTP/2
- Status codes and what they signal to clients

### The Client-Server Model
- Why we separate concerns across a network
- What guarantees the network provides — and does NOT provide
- Latency vs throughput

### APIs
- REST conventions and their tradeoffs
- Idempotency of HTTP methods (GET, POST, PUT, DELETE)
- Why idempotency matters for retry logic

### Databases — Basics
- Why we use a database instead of a file
- ACID properties and what each one actually means
- The difference between a read and a write at the storage level

### Indexing
- Why table scans are slow
- How a B-tree index works mechanically
- Write overhead of indexes
- When NOT to add an index

### Transactions
- What a transaction guarantees
- Isolation levels (read committed, repeatable read, serializable)
- What anomalies each level prevents
- The performance cost of higher isolation

---

## Teaching Sequence

Start here:
```
You hit an API endpoint. The server reads from a database and returns a response.
What are all the things that can go wrong between your client and the database row?
```

Use the user's answer to identify which foundations need reinforcement.

---

## Failure Modes to Cover

- Partial writes / torn reads
- Dirty reads and what they produce in production
- Transaction deadlocks
- Network timeouts without rollback
- Index missing on a join column (discovered in an incident)

---

## Interview vs Production

**Interview:** "Explain ACID" — usually expects a clean recitation.

**Production:** ACID guarantees depend on the database, isolation level, and how you've configured transactions. Serializable sounds great until you hit lock contention at scale.

---

## Practice Exercise

```
A user updates their profile. The update writes to a users table and a search index.
The users table write succeeds. The search index write fails.

What is the system state?
How would you detect this?
How would you fix it?
What would you do differently in the design?
```

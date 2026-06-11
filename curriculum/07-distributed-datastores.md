# 07 — Distributed Datastores

## Dependency
05-consistency-models, 06-consensus-systems

## Goal
Understand how large-scale datastores distribute, replicate, and partition data — and what tradeoffs each approach introduces.

---

## Topics

### Why Distribute a Datastore

- A single machine has limits: storage, IOPS, memory, network
- Scaling vertically has a ceiling and a single point of failure
- Horizontal scaling distributes both load and data

### Sharding / Partitioning

- Split data across multiple nodes
- Range partitioning: route by key range (easy range queries, potential hotspots)
- Hash partitioning: route by hash of key (even distribution, no range queries)
- Consistent hashing: minimize remapping when nodes are added/removed
- Hotspot problem: certain keys receive disproportionate traffic

### Replication

- Copy data to multiple nodes for fault tolerance and read scaling
- Single-leader: one primary accepts writes, replicas serve reads
- Multi-leader: multiple nodes accept writes (conflict resolution required)
- Leaderless: any node accepts writes, quorum determines correctness (Dynamo-style)

### Conflict Resolution

- Last-Write-Wins: use timestamp, simple but loses data on concurrent writes
- Multi-Version Concurrency (MVCC): keep multiple versions, resolve at read time
- CRDTs (Conflict-free Replicated Data Types): data structures that merge automatically
- Application-level resolution: expose conflicts to the application (Amazon shopping cart)

### Vector Clocks

- Track causality across distributed writes without a global clock
- Each node increments its own counter on each write
- Compare vector clocks to determine: happened-before, concurrent, or identical
- Concurrent writes may require conflict resolution

### Gossip Protocols

- Nodes propagate state changes by randomly selecting peers and exchanging state
- Eventual convergence without central coordination
- Used by: Cassandra, DynamoDB, Redis Cluster for cluster membership

### Notable Datastores

| System | Model | Consistency | Use Case |
|--------|-------|-------------|----------|
| Cassandra | Leaderless, wide-column | Tunable (ONE to QUORUM) | Write-heavy, time-series |
| DynamoDB | Leaderless | Eventually consistent / strong | High scale, key-value |
| CockroachDB | Raft per range | Serializable | Distributed SQL |
| Redis Cluster | Hash slots, single-leader per slot | Eventual (async replication) | Cache, low-latency reads |
| Spanner | Paxos, TrueTime | External consistency | Global OLTP |

---

## Teaching Sequence

Start here:
```
Your user table has 10 billion rows. Your single Postgres instance is at capacity.

How do you scale it?
```

Follow their answer. If they say "sharding" — ask how. If they say "read replicas" — push on write scaling. Use the conversation to reveal the tradeoffs of each approach.

---

## Failure Modes to Cover

- Hotspot shard degrading performance for all users with that key prefix
- Replication lag causing stale reads after leader failover
- Clock skew invalidating last-write-wins conflict resolution
- Re-sharding causing availability gaps during data migration
- Gossip convergence delay causing split view of cluster membership

---

## Interview vs Production

**Interview:** "Shard by user ID, use consistent hashing" is a solid interview answer.

**Production:** Sharding decisions are some of the hardest to change after the fact. The choice of shard key affects query patterns, hotspot risk, and cross-shard transaction complexity for the entire lifetime of the system. Treat it like a schema migration, not a configuration choice.

---

## Practice Exercise

```
You're designing a messaging system like WhatsApp.
Messages need to be stored at scale (billions per day).
Users need to read their message history efficiently.

1. What would you shard on?
2. What happens when a user sends a message to a group with 500 members — how do you fan out?
3. How do you handle a user who sends 10,000 messages per second (hotspot)?
4. How do you ensure messages are delivered in order within a conversation?
5. What consistency model is acceptable for message reads?
```

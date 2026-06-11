# 06 — Consensus Systems

## Dependency
05-consistency-models (linearizability, replication lag)

## Goal
Understand how distributed systems agree on a single value when nodes can fail and messages can be delayed.

---

## Topics

### Why Consensus Is Hard

- In a single process, agreeing on a value is trivial
- In a distributed system: nodes can crash, messages can be lost or delayed, clocks differ
- You cannot distinguish a crashed node from a slow one (FLP impossibility)

### The Consensus Problem

- Multiple nodes must agree on a single value
- Agreement must be reached even if some nodes fail
- Once decided, the value cannot change

### Paxos

- The foundational consensus algorithm
- Two phases: Prepare/Promise and Accept/Accepted
- Only one value can be chosen per round
- Notoriously difficult to understand and implement correctly
- Multi-Paxos: extends Paxos for a continuous log of decisions

### Raft

- Designed to be understandable — same guarantees as Paxos, clearer structure
- Leader election: one node becomes leader, handles all writes
- Log replication: leader replicates entries to followers, commits when majority acks
- Terms: monotonically increasing numbers that identify leadership periods
- Key property: a node can only win an election if its log is at least as up-to-date as the majority

### Leader Election

- Why you need a single leader for strong consistency
- Split-brain: two nodes both believe they are the leader
- How Raft prevents split-brain: majority quorum requirement
- Why you need an odd number of nodes (3, 5, 7)

### Quorums

- A majority of nodes must agree for a decision to be committed
- With 3 nodes: need 2 (can tolerate 1 failure)
- With 5 nodes: need 3 (can tolerate 2 failures)
- Read quorum + Write quorum > N ensures overlap (at least one node has the latest value)

### Practical Systems Built on Consensus

- ZooKeeper: distributed coordination using ZAB (Zookeeper Atomic Broadcast)
- etcd: key-value store using Raft — used by Kubernetes
- CockroachDB: distributed SQL using Raft per range

---

## Teaching Sequence

Start here:
```
You have three database replicas. The primary crashes.
Two replicas are still running.

How do they decide which one becomes the new primary?
What prevents both from becoming primary?
What happens to writes that were on the crashed primary but not yet replicated?
```

Let the user reason through it. Introduce Raft as a formalization of what they're describing.

---

## Failure Modes to Cover

- Network partition with even number of nodes (no majority possible, system halts)
- Split-brain from missed heartbeat (too-aggressive election timeout)
- Log divergence after leader failure (un-committed entries rolled back)
- Stale leader (old leader isolated from majority, still accepting writes it thinks will commit)

---

## Interview vs Production

**Interview:** "Explain Raft" — walk through leader election and log replication at a high level.

**Production:** You almost never implement Raft yourself. You choose etcd, ZooKeeper, or a database that uses it internally. The real question is: what does your system do when the consensus layer is unavailable?

---

## Practice Exercise

```
You have a 5-node Raft cluster.
Nodes: A, B (Leader), C, D, E

A network partition splits the cluster: {A, B} and {C, D, E}.

1. What happens in the {C, D, E} partition?
2. What happens to writes sent to B while it is isolated?
3. When the partition heals, what happens to B's divergent entries?
4. How does a client know which node is the current leader?
5. What would you do differently if you needed zero downtime during leader transitions?
```

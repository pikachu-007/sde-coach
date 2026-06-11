# 05 — Consistency Models

## Dependency
04-distributed-reliability (partial failures, distributed state)

## Goal
Develop precise reasoning about what consistency guarantees a system provides and what anomalies become possible when those guarantees are weakened.

---

## Topics

### Why Consistency Is Hard in Distributed Systems

- A single database can provide strong consistency relatively easily
- Distributed systems replicate data for availability and performance
- Replication introduces lag — replicas may be behind the primary
- When you read from a replica, you might not see the latest write

### Consistency Models (weakest to strongest)

#### Eventual Consistency
- All replicas will converge to the same value — eventually
- No guarantee about when
- Reads may return stale data
- Example: DNS propagation, S3 (historically), shopping cart systems

#### Monotonic Read Consistency
- Once you read a value, you will never read an older value
- Prevents: reading "new comment" then refreshing and seeing it disappear

#### Read-Your-Writes Consistency
- After you write, you will always see your own write
- Prevents: update profile, refresh, see old profile
- Common solution: route reads to primary for a time window after writes

#### Causal Consistency
- Operations that are causally related are seen in order by all nodes
- "I replied to your message" — if you can see my reply, you can see the original message
- Stronger than eventual, weaker than sequential

#### Sequential Consistency
- All operations appear to execute in some sequential order
- Every node sees the same order
- Does not require real-time alignment

#### Linearizability (Strong Consistency)
- Every operation appears to take effect instantaneously at some point between its start and end
- The strongest practical consistency model
- Most expensive: requires coordination across replicas

### CAP Theorem

- In the presence of a network partition, a distributed system must choose between:
  - **Consistency** — every read returns the most recent write
  - **Availability** — every request receives a response (may be stale)
- Partition tolerance is not optional in a real distributed system
- CAP is often misapplied — it only applies during a partition, not steady state

### PACELC

- An extension of CAP that applies during normal operation
- During normal operation, you also choose between latency and consistency
- Low-latency reads often require serving from the nearest replica (potentially stale)

---

## Teaching Sequence

Start here:
```
You write a post on a social network. You refresh the page immediately.
Your post doesn't appear.

What happened?
Is this a bug?
What would it take to prevent this?
What would you give up to prevent it?
```

Use this to introduce replica lag and then walk through the models as answers to different questions.

---

## Failure Modes to Cover

- Read-your-writes violated (user edits profile, sees old version)
- Stale read causes incorrect business decision (inventory count)
- Two users see conflicting values during a partition
- System incorrectly assumes strong consistency from an eventually consistent store

---

## Interview vs Production

**Interview:** CAP theorem is almost always asked. Expected answer: can't have both C and A during a partition, must choose.

**Production:** CAP is a blunt instrument. PACELC and specific consistency models (linearizability, causal) are more actionable. The real question is: what anomalies can your business tolerate?

---

## Practice Exercise

```
A distributed inventory system has three replicas.

A customer reads "1 item in stock" from Replica A and places an order.
At the same time, another customer reads "1 item in stock" from Replica B and places an order.

1. What consistency model was in use?
2. What is the outcome?
3. How would linearizability have prevented this?
4. What is the cost of using linearizable reads for every inventory check?
5. How would you design this system to be correct without paying the full linearizability cost?
```

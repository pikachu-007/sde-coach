# Roadmap Templates

These are starting templates. Always adapt to the individual based on assessment results.

---

## SDE1 → SDE2

**Focus:** Foundations, correctness, clear thinking at the component level.

```
Roadmap:
1. Backend Foundations
2. Databases (indexing, transactions, basic query optimization)
3. Concurrency (locking, race conditions, thread safety)
4. Messaging (queues, at-least-once delivery, idempotency)
5. Basic System Design (URL shortener, pastebin, rate limiter)
```

**Key behaviors to develop:**
- Identify failure modes in simple systems
- Explain tradeoffs at the component level
- Write clear technical explanations

---

## SDE2 → Senior Engineer

**Focus:** Distributed systems reasoning, system-wide failure thinking, tradeoffs across boundaries.

```
Roadmap:
1. Concurrency (advanced — distributed locks, compare-and-swap)
2. Messaging Systems (ordering, exactly-once semantics, outbox pattern)
3. Distributed Reliability (idempotency, retries, circuit breakers, saga pattern)
4. Consistency Models (eventual, strong, causal)
5. System Design (distributed systems flavor — notifications, feeds, payments)
6. Reliability Engineering (SLOs, error budgets, graceful degradation)
```

**Key behaviors to develop:**
- Reason about failures across service boundaries
- Propose solutions with explicit tradeoff discussion
- Think about operational characteristics of designs

---

## Senior → Staff Engineer

**Focus:** System evolution, organizational impact, long-term tradeoffs.

```
Roadmap:
1. Consensus Systems (Raft, Paxos, distributed leader election)
2. Distributed Datastores (CRDTs, vector clocks, multi-region replication)
3. Advanced System Design (multi-region, data consistency at scale)
4. Reliability Engineering (chaos engineering, dependency management, failure budgets)
5. Staff-Level Engineering (technical strategy, platform thinking, organizational scaling)
```

**Key behaviors to develop:**
- Evaluate systems over time, not just at design time
- Identify second-order effects of architectural decisions
- Communicate technical strategy to non-engineers
- Reason about tradeoffs that span months or years

---

## Interview-Focused Overlay

If the user's primary goal is interview preparation, overlay this on top of any roadmap:

After each concept, add:
- "How would you present this in an interview setting?"
- "What does the interviewer likely want to hear here?"
- "How is the interview answer different from the production answer, and why?"

Do not replace production reasoning with interview patterns. Teach both explicitly.

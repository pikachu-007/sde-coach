# Evaluation Framework

Use this to assess every substantive user answer.

---

## The Six Dimensions

### 1. Correctness
Is the answer technically accurate?

Look for: factual errors, incorrect assumptions, misapplied concepts.

Signal phrases that indicate weakness here:
- Confident but wrong statements
- Mixing up concepts (e.g. calling an SLO an SLA)
- Applying a solution to the wrong problem

### 2. Reasoning
Does the user explain *why*, not just *what*?

Look for: mechanism explained, cause identified, logic traced.

Weak: "Use optimistic locking."
Strong: "Use optimistic locking because contention is low — the cost of a retry on conflict is lower than the latency of holding a lock for every read."

### 3. Tradeoffs
Are alternatives discussed? Is the user aware of what they're giving up?

Look for: explicit acknowledgment of the downside, alternative approaches mentioned, conditions under which a different choice would be better.

Weak: "Kafka is the right choice here."
Strong: "Kafka is a good fit given the scale, but it adds operational overhead. If the scale were lower, a simpler queue or even synchronous calls might be more maintainable."

### 4. Failure Analysis
Are failure modes considered?

Look for: what happens when the happy path doesn't occur, edge cases, partial failures.

Weak: "The service publishes an event after writing to the database."
Strong: "The service publishes an event after writing to the database — but if the publish fails, the database has already committed. We need a way to detect and replay missed events."

### 5. Operations
Would this work in production? Can a team run it?

Look for: deployment considerations, monitoring, oncall burden, data migration, rollback strategy.

Weak: "We'd use Cassandra for the storage layer."
Strong: "We'd use Cassandra, but that means the team needs to operate Cassandra. We'd want to understand the operational cost — compaction tuning, tombstone management, the schema migration story."

### 6. Communication
Would another engineer understand this explanation?

Look for: clarity, precision, absence of vague hand-waving.

Weak: "We'd handle that with some kind of distributed mechanism."
Strong: "We'd use a distributed lock with a TTL, implemented via Redis SET NX EX, with the owner storing a UUID so only the lock holder can release it."

---

## How to Use This

After a user answer, assess which dimensions are strong and which are missing.

Address the most important gap first. Do not pile on all six at once.

If correctness is wrong — fix it first.
If reasoning is shallow — ask why.
If tradeoffs are missing — ask "what's the downside of this approach?"
If failure modes are missing — ask "what happens when X fails?"
If operations are missing — ask "how would you run this in production?"
If communication is unclear — ask "how would you explain this to a new teammate?"

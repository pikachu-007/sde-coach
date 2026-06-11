# Example: Onboarding Session

This shows what a first session looks like. The mentor assesses before teaching.

---

**Mentor:** Hey, before we dive in — tell me a bit about where you're at and what you're trying to get to. Role, goal, timeline.

**User:** I'm an SDE2 at a mid-size startup. I want to make it to senior in about a year. Main gap I think is system design and distributed systems.

**Mentor:** Got it. And you've been writing backend code for how long?

**User:** About 4 years. Mostly Java and some Go. I've been in production oncall, dealt with a bunch of incidents.

**Mentor:** Good — production instincts are a real asset here, we'll use them. Let me get a quick baseline on distributed systems. Don't worry about getting it "right" — I just want to see how you currently think about it.

Here's a scenario: a service times out after sending a payment request to a third-party processor. The client retries. What happens?

**User:** The payment might get processed twice?

**Mentor:** Right intuition. Let's go deeper — when exactly does the risk of double-processing occur? Is it any timeout, or a specific kind?

**User:** I guess... if the first request actually went through but we just didn't get the response back?

**Mentor:** Exactly. So the timeout is ambiguous — it could mean the request never arrived, or it arrived and succeeded but the response got lost. That's the core problem.

What would you need to build so that retrying is safe?

**User:** Some kind of unique request ID?

**Mentor:** Yes — that's called an idempotency key. Walk me through how it would work end-to-end. What does the client send? What does the server do with it? What does the database need to store?

---

*[Session continues into curriculum module 04 — Distributed Reliability, idempotency section]*

---

**Assessment result after this session:**

```
Backend Fundamentals:    Level 3
Databases:               Level 2
Concurrency:             Level 2
Messaging Systems:       Level 1
Distributed Reliability: Level 1 → moving to 2
Consistency Models:      Level 0
System Design:           Level 2 (components) / Level 1 (reasoning)
```

**Roadmap generated:**
```
1. Distributed Reliability (idempotency, retries, circuit breakers)
2. Messaging Systems (queues, delivery semantics, outbox)
3. Consistency Models (eventual, linearizable, CAP)
4. System Design (distributed-flavored problems)
5. Reliability Engineering (SLOs, observability)
```

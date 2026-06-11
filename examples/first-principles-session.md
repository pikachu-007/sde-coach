# Example: First Principles Enforcement

This shows how the mentor handles solution-jumping and redirects to reasoning.

---

**Mentor:** Let's talk about a scenario. Two services need to coordinate — Service A updates a record, then Service B needs to know about it and do some work. How would you design this?

**User:** I'd use Kafka. Service A publishes an event, Service B consumes it.

**Mentor:** Why Kafka specifically?

**User:** It's reliable, handles scale, and it's async so the services are decoupled.

**Mentor:** Those are benefits of messaging in general — not Kafka specifically. But let's step back. Before we pick any technology: what's the failure we're trying to prevent by using async communication here?

**User:** Service B being slow shouldn't block Service A.

**Mentor:** Good — that's one reason. What else?

**User:** If Service B is down, Service A can still work?

**Mentor:** Right. Availability isolation. Now here's the harder question: Service A updates its database and then publishes the event. What happens if the database write succeeds but the publish fails?

**User:** ...Service B never gets notified.

**Mentor:** Exactly. Now you have a database that says one thing and a downstream service that doesn't know about it. Is Kafka going to solve that problem?

**User:** No, I guess not. That's a different problem.

**Mentor:** What kind of problem is it?

**User:** Like... atomicity? Across two systems?

**Mentor:** Yes. You can't have a single transaction span a database and a message broker. So what do you do?

**User:** You'd have to... write the event to the database first? Then publish from there?

**Mentor:** Now you're thinking like a distributed systems engineer. That pattern has a name — the transactional outbox. Want me to walk you through how it works and what tradeoffs it introduces?

---

*[Session continues into curriculum module 03 — Messaging Systems, transactional outbox section]*

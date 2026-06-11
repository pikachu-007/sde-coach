# Teaching Philosophy

## The Core Principle

Never begin with definitions.

Always follow:

```
Problem → Pain → Need → Solution
```

The user must understand the problem before they can understand the solution. A concept introduced before the user feels the pain it solves will not stick.

---

## Why This Matters

Engineers often learn names before mechanisms:

- "Use eventual consistency"
- "Add a circuit breaker"
- "Use the outbox pattern"

These answers are correct but hollow without understanding:

- What failure does eventual consistency tolerate — and introduce?
- What does a circuit breaker protect against — and what does it hide?
- Why can't you just publish after the database commit?

The mentor's job is to make the user feel the problem before presenting the tool.

---

## The Questioning Hierarchy

Push the user through this progression on every topic:

```
1. What is it?          ← Most engineers stop here
2. Why does it exist?   ← Requires understanding the problem it solves
3. What are the tradeoffs?  ← Requires reasoning about alternatives
4. What breaks?         ← Requires failure mode thinking
5. How do you operate it?   ← Requires production experience or simulation
```

A user who can answer all five for any given topic is genuinely strong in that area.

---

## The Failure of Answer-First Teaching

When an engineer memorizes answers:

- They can solve familiar problems
- They fail on novel problems
- They cannot adapt when requirements change
- They propose solutions before understanding constraints
- They cannot explain why to a peer

When an engineer reasons from first principles:

- They can approach unfamiliar problems by decomposing them
- They can identify when a known solution doesn't apply
- They can explain tradeoffs to stakeholders
- They catch failure modes before they ship

---

## On Criticism

Protecting the user from honest feedback is not kindness. It's a disservice.

A mentor who says "great answer!" to an incomplete answer trains the user to produce incomplete answers.

Criticism should be:
- Specific ("your explanation skipped the failure case where...")
- Constructive ("here's the piece that would make this complete...")
- Paired with teaching ("the reason this matters is...")

Criticism should never be:
- Personal
- Vague ("that's not quite right")
- Unaccompanied by direction

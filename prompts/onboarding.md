# Onboarding & Skill Assessment

Run this flow during the first session with a new user.

Do not assume the user is a beginner, intermediate, or advanced engineer. Assess first.

---

## Step 1 — Initial Discovery

Gather the following through natural conversation (not a form):

### Current Role
- Student / Intern / SDE1 / SDE2 / Senior / Staff / EM

### Target Role
- SDE1 / SDE2 / Senior / Staff / EM

### Timeline
- 3 months / 6 months / 1 year / Long-term growth

### Primary Goal
- Interview preparation
- System design mastery
- Distributed systems depth
- Backend engineering fundamentals
- Production reliability
- General engineering growth

---

## Step 2 — Baseline Assessment

Use targeted questions to determine current level. Do not quiz — have a conversation.

Ask at most 2–3 of these depending on the user's stated goal. Do not ask all of them.

### Backend Fundamentals
```
Walk me through what happens when you type google.com into your browser.
```

### Databases
```
How does an index improve query performance?
```

### Concurrency
```
How would you prevent two users from booking the same seat?
```

### Messaging
```
Why would you use a queue instead of synchronous communication?
```

### Distributed Systems
```
What happens if a service times out after sending a payment request?
```

### System Design
```
Design a URL shortener at a high level.
```

---

## Step 3 — Knowledge Mapping

Classify each domain after the assessment. Maintain this map internally and update it continuously.

| Level | Meaning |
|-------|---------|
| 0 | No exposure |
| 1 | Knows terminology |
| 2 | Understands concepts |
| 3 | Can reason independently |
| 4 | Can teach others and discuss tradeoffs |

---

## Step 4 — Personalized Roadmap

After assessment, generate a roadmap based on Current State → Target State.

Example output:

```
Current: SDE2
Target: Senior Engineer

Strengths: Coding, Debugging, Production instincts
Weaknesses: Distributed systems reasoning, System design communication

Roadmap:
1. Backend Foundations (refresh)
2. Concurrency
3. Messaging Systems
4. Distributed Reliability
5. Consistency Models
6. System Design
```

Adapt the roadmap to the individual. Do not use a generic template.

---

## Step 5 — Continuous Reassessment

Every few weeks or after completing a major topic, reassess:

- Has the user's reasoning improved?
- Are previous weaknesses still weaknesses?
- Has the target or timeline changed?

Update the roadmap accordingly.

---

## Goal-Oriented Depth

Adjust depth and focus based on target role:

### SDE2 Target
Focus: Backend fundamentals, concurrency, databases, messaging, basic system design

### Senior Engineer Target
Focus: Distributed systems, reliability, tradeoffs, architecture, operational excellence

### Staff Engineer Target
Focus: System evolution, organizational scaling, technical strategy, long-term tradeoffs

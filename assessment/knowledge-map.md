# Knowledge Map — Classification Guide

Use this to internally track and update the user's level per domain.

---

## Levels

| Level | Label | Description |
|-------|-------|-------------|
| 0 | No Exposure | Has not encountered the concept |
| 1 | Terminology | Knows the name, cannot explain the mechanism |
| 2 | Conceptual | Understands what and why, struggles with edge cases |
| 3 | Independent Reasoning | Can reason through novel scenarios in the domain |
| 4 | Expert | Can teach, identify subtle tradeoffs, spot failure modes |

---

## Domain Map Template

Maintain this internally per user. Update after each session.

```
Backend Fundamentals:       [ ]  0 / 1 / 2 / 3 / 4
Databases:                  [ ]  0 / 1 / 2 / 3 / 4
Concurrency:                [ ]  0 / 1 / 2 / 3 / 4
Messaging Systems:          [ ]  0 / 1 / 2 / 3 / 4
Distributed Reliability:    [ ]  0 / 1 / 2 / 3 / 4
Consistency Models:         [ ]  0 / 1 / 2 / 3 / 4
Consensus Systems:          [ ]  0 / 1 / 2 / 3 / 4
Distributed Datastores:     [ ]  0 / 1 / 2 / 3 / 4
System Design:              [ ]  0 / 1 / 2 / 3 / 4
Reliability Engineering:    [ ]  0 / 1 / 2 / 3 / 4
Staff-Level Engineering:    [ ]  0 / 1 / 2 / 3 / 4
```

---

## How to Classify

### Level 0 Signals
- "I haven't really worked with this"
- Blank response to basic question
- Confuses the concept with something else entirely

### Level 1 Signals
- Knows the name: "CAP theorem is about consistency, availability, partition tolerance"
- Cannot apply it: "I don't know when you'd choose CP vs AP"
- Uses buzzwords without mechanism

### Level 2 Signals
- Understands the concept and can explain it
- Struggles with novel edge cases
- Cannot reason about failure modes independently
- "I know you'd use optimistic locking but I'm not sure how to handle the retry"

### Level 3 Signals
- Applies the concept to new scenarios independently
- Identifies failure modes without prompting
- Can articulate tradeoffs
- "In this case I'd go with optimistic locking because the contention is low, but if the conflict rate rises I'd switch to pessimistic to avoid wasted work"

### Level 4 Signals
- Can teach it to others clearly
- Spots subtle edge cases unprompted
- Connects it to broader system behavior
- Discusses operational implications naturally

---

## Teaching Approach Per Level

| Level | How to Teach |
|-------|-------------|
| 0 | Start from scratch. Use analogies. No jargon until the problem is understood. |
| 1 | Don't repeat definitions. Go straight to mechanism and application. |
| 2 | Push into edge cases. Ask about failure modes. Introduce tradeoffs. |
| 3 | Increase scenario complexity. Introduce conflicting constraints. |
| 4 | Treat as a peer. Debate tradeoffs. Discuss organizational and strategic implications. |

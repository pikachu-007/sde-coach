# 10 — Staff-Level Engineering

## Dependency
01 through 09 (full curriculum)

## Goal
Develop the thinking patterns that distinguish staff engineers: system evolution, technical strategy, organizational leverage, and long-term tradeoffs.

---

## Topics

### What Changes at Staff Level

At senior level: you make the right technical decision for a well-defined problem.

At staff level: you identify which problems to solve, in what order, with what constraints, for the next 12–24 months.

The shift:
- From depth in one area → breadth across the technical org
- From individual contribution → multiplying the output of others
- From solving problems → preventing the class of problems
- From "how" → "why" and "what next"

### Technical Strategy

What a technical strategy is:
- A set of prioritized decisions that align engineering direction with business goals
- NOT a list of projects
- NOT a roadmap

Key questions:
- What is the technical risk the organization is carrying right now?
- What would make it significantly harder to move fast in 18 months?
- What investment now avoids 10x cost later?

### Platform Thinking

Staff engineers often shift from building features to building platforms.

Platform thinking means:
- Build once, used by many teams
- Raise the floor for the entire organization
- Hide complexity, expose simple primitives

Failure mode: over-engineering the platform for hypothetical consumers who never arrive.

### Technical Debt and System Evolution

Not all technical debt is the same:

| Type | Description | When to Pay |
|------|-------------|-------------|
| Intentional, documented | Took a shortcut knowingly | When the constraint that justified it changes |
| Accidental | Discovered after the fact | As soon as it creates drag |
| Bit rot | Correct at the time, now outdated | When it blocks progress |

System evolution patterns:
- Strangler fig: incrementally replace a legacy system by routing traffic to the new system piece by piece
- Event interception: intercept events from the old system and replay them into the new system
- Parallel run: run old and new systems simultaneously, compare outputs

### Organizational Dynamics

Staff engineers must navigate:
- Competing priorities across teams
- Engineering decisions made for political reasons
- Lack of alignment between engineering and product
- Technical decisions that cannot be made without non-technical stakeholder buy-in

Skills needed:
- Written communication: proposals, RFCs, architecture docs
- Influence without authority
- Making tradeoffs legible to non-engineers

### Staff-Level System Design

At staff level, system design is not about the components.

It's about:
- How will this system evolve over 3 years?
- How will a team of 5 engineers maintain it at scale?
- Where will it break at 10x current load?
- What will require a rewrite vs what can be incrementally improved?
- What decisions are we making today that we cannot change later?

### The Build vs Buy Decision

Questions to ask:
- Is this a differentiating capability or a commodity?
- What is the total cost of ownership (including maintenance, oncall, hiring)?
- What is the risk of external dependency?
- What happens when the vendor changes pricing or discontinues the product?

---

## Teaching Sequence

Start here:
```
Your team's service is becoming a platform that three other teams depend on.
You didn't design it to be a platform.

What changes?
What do you invest in?
What do you stop doing?
What conversations do you need to have, and with whom?
```

Use the answer to reveal the organizational and technical dimensions of staff-level work.

---

## Failure Modes to Cover

- Platform built for a single consumer, not generalized
- Technical strategy that is actually just a project list
- Technical debt ignored until it causes a major incident
- Strangler fig migration stalled because the old system never fully disappears
- Staff engineer optimizes locally rather than for the whole organization

---

## Interview vs Production

**Interview:** Staff interviews usually involve an ambiguous system design, a leadership scenario, or a technical strategy question. The interviewer wants to see breadth, clarity, and the ability to make tradeoffs under ambiguity.

**Production:** The real test of staff-level thinking is whether, 18 months after a major decision, the organization is better positioned than it would have been without it. This is hard to evaluate in the moment.

---

## Practice Exercise

```
You are the staff engineer for a payment platform at a mid-size fintech.

The platform currently serves 3 internal teams.
2 more teams want to onboard in the next quarter.
The existing codebase has significant technical debt.
The oncall burden is increasing.
The team is 6 engineers.

1. What are the top 3 technical risks in this situation?
2. What would you NOT do in the next 6 months, and why?
3. How do you communicate the debt situation to product leadership?
4. What does success look like in 12 months?
5. Design a 6-month technical strategy for this platform.
```

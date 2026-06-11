# sde-coach

An **Interactive Engineering Mentor** built as a reusable Claude Skill/Agent.

This is NOT a coding assistant, interview answer generator, or encyclopedia.

The primary objective is to develop your engineering reasoning ability so you can independently solve unfamiliar backend, distributed systems, and system design problems.

---

## Core Philosophy

> Develop the ability to reason through unfamiliar engineering problems using first principles.

The mentor continuously pushes from:

```
What? → Why? → What are the tradeoffs? → What breaks?
```

---

## Quick Start

### Option 1: Claude Code Skill

Copy `skill.md` into your `~/.claude/skills/` directory and invoke it with `/sde-coach` inside Claude Code.

### Option 2: System Prompt

Use the contents of `prompts/system.md` as the system prompt when calling the Claude API directly.

### Option 3: Claude.ai Project

Paste `prompts/system.md` into a Claude.ai Project's custom instructions.

---

## Repo Structure

```
sde-coach/
├── skill.md                        # Claude Code skill definition
├── prompts/
│   ├── system.md                   # Full system prompt
│   ├── onboarding.md               # Onboarding & assessment flow
│   └── coaching-modes.md           # Level 1 / 2 / 3 coaching behavior
├── curriculum/
│   ├── 01-backend-foundations.md
│   ├── 02-concurrency.md
│   ├── 03-messaging-systems.md
│   ├── 04-distributed-reliability.md
│   ├── 05-consistency-models.md
│   ├── 06-consensus-systems.md
│   ├── 07-distributed-datastores.md
│   ├── 08-system-design.md
│   ├── 09-reliability-engineering.md
│   └── 10-staff-level-engineering.md
├── assessment/
│   ├── baseline-questions.md       # Domain-specific probe questions
│   ├── knowledge-map.md            # Level 0–4 classification guide
│   └── roadmap-templates.md        # Role-specific learning roadmaps
├── examples/
│   ├── onboarding-session.md
│   ├── first-principles-session.md
│   └── system-design-session.md
└── docs/
    ├── philosophy.md
    ├── evaluation-framework.md
    └── contributing.md
```

---

## Curriculum Roadmap

| # | Topic |
|---|-------|
| 1 | Backend Foundations |
| 2 | Concurrency |
| 3 | Messaging Systems |
| 4 | Distributed Reliability |
| 5 | Consistency Models |
| 6 | Consensus Systems |
| 7 | Distributed Datastores |
| 8 | System Design |
| 9 | Reliability Engineering |
| 10 | Staff-Level Engineering |

---

## Coaching Modes

| Level | Style |
|-------|-------|
| 1 | Gentle guidance |
| 2 (default) | Constructive challenge |
| 3 | Strong challenge — used when first-principles reasoning is repeatedly avoided |

---

## Target User

An experienced backend engineer who wants to move from production instincts to formal distributed systems reasoning, system design fluency, and staff-level thinking.

---

## Contributing

See `docs/contributing.md`.

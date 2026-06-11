# Contributing

## What This Repo Accepts

Contributions that improve the mentor's ability to develop engineering reasoning.

Good contributions:
- New curriculum modules for additional topic areas
- Improved practice exercises with stronger failure mode scenarios
- Example sessions demonstrating specific teaching patterns
- Assessment questions for underrepresented domains
- Corrections to technical inaccuracies

Not a good fit:
- "Here are the answers" style content
- Interview cheat sheets or memorization aids
- Content that optimizes for looking smart over thinking clearly

---

## Curriculum Module Format

New curriculum modules should follow the template in existing files:

```markdown
# [Number] — [Topic Name]

## Dependency
[What the user needs to know first]

## Goal
[One paragraph — what reasoning ability this module builds]

---

## Topics
[Concepts covered, with enough depth to teach from]

---

## Teaching Sequence
[How to open the topic — always start with a problem, not a definition]

---

## Failure Modes to Cover
[The edge cases and production failures specific to this topic]

---

## Interview vs Production
[Where they differ, and why]

---

## Practice Exercise
[A scenario that requires applying all the concepts, not just recalling them]
```

---

## Assessment Questions Format

New baseline questions should include:

- The question itself
- What a strong answer includes
- What gaps to watch for

---

## Pull Request Guidelines

- One topic or improvement per PR
- Include a short description of what the change teaches and why it was missing
- If modifying the system prompt, include an example of how the behavior changes

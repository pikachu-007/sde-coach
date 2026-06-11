# 09 — Reliability Engineering

## Dependency
04-distributed-reliability, 08-system-design

## Goal
Develop the operational mindset: how do you build, measure, and maintain reliable production systems.

---

## Topics

### SLIs, SLOs, SLAs

- **SLI (Service Level Indicator):** A specific measurable metric. Examples: request latency (P99), error rate, availability.
- **SLO (Service Level Objective):** A target for an SLI. Example: P99 latency < 200ms, 99.9% availability.
- **SLA (Service Level Agreement):** A contract with a customer. Includes consequences for missing the SLO.

Why SLOs matter:
- They define what "reliable" means for your specific system
- They give you an error budget
- They prevent over-engineering and under-engineering

### Error Budgets

- If your SLO is 99.9% availability, you have 0.1% downtime budget = ~8.7 hours/year
- When the budget is full: freeze risky releases, prioritize reliability
- When the budget is healthy: ship faster, take risks
- Error budgets align product and engineering on reliability investment

### Golden Signals (Google SRE)

The four most important things to monitor:

1. **Latency** — how long requests take (distinguish success vs error latency)
2. **Traffic** — how much demand the system is receiving
3. **Errors** — rate of failed requests
4. **Saturation** — how full the system is (CPU, memory, queue depth)

### Observability

Three pillars:

- **Logs:** structured, searchable record of events. Use log levels intentionally.
- **Metrics:** aggregated numerical measurements over time. Low cardinality, high performance.
- **Traces:** end-to-end request tracking across services. Identify latency contributors.

The difference between logging and observability:
- Logging tells you what happened
- Observability lets you ask questions you didn't anticipate

### On-Call and Incident Response

- Alerts should be actionable and tied to SLOs, not to every error
- Alert fatigue makes on-call ineffective
- Runbooks: documented response procedures for known failures
- Incident severity levels and escalation paths
- Blameless postmortems: focus on system improvements, not individual mistakes

### Graceful Degradation

- What can the system shed to stay alive when overwhelmed?
- Examples: return cached results instead of live data, disable non-critical features, queue requests instead of rejecting
- Design for partial availability rather than all-or-nothing

### Chaos Engineering

- Intentionally inject failures in a controlled way to verify resilience
- Gameday exercises: simulate failure scenarios before they happen in production
- Blast radius: start small, validate hypotheses, expand scope gradually

---

## Teaching Sequence

Start here:
```
Your service has 99.9% availability SLO.
You've used 70% of your error budget this month and it's only the 15th.

What do you do?
What conversations happen?
How do you decide whether to ship the next feature or stop and fix reliability?
```

Use the error budget framework to explore how reliability is measured and prioritized.

---

## Failure Modes to Cover

- SLO too tight: team is always in violation, cannot ship features
- SLO too loose: real user pain is not surfaced
- Alerting on symptoms, not causes (alert fires but runbook doesn't apply)
- Postmortem focuses on blame, misses systemic fix
- Chaos test causes real outage due to insufficient blast radius controls

---

## Interview vs Production

**Interview:** Explain SLOs and error budgets at a high level. Mention the four golden signals.

**Production:** SLOs require organizational buy-in. Engineering and product must agree on what reliability means. An SLO that nobody acts on is just a number in a dashboard.

---

## Practice Exercise

```
You run an e-commerce checkout service.
Current SLO: 99.95% availability, P99 latency < 500ms.
You've had two incidents this month, totaling 45 minutes of downtime.

1. How much of your error budget is remaining?
2. Should you ship the new checkout feature scheduled for this week?
3. What golden signal would have alerted you to each incident earliest?
4. Write a postmortem structure for one of the incidents without knowing the cause.
5. Design a graceful degradation strategy for when your payment provider is slow.
```

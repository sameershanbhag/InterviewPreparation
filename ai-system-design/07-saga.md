# 7. Saga Pattern

<p class="crumb">AI System Design: Patterns for Production · Part 3: Staying Up Under Load · Chapter 7 of 12 · <a href="README.md">Index</a></p>

**Concept.** A multi-step transaction across services where every step has an **undo** (compensating action). If a step fails, run the undos in reverse.

![](diagrams/saga.png)

**Simple example.** A travel agent AI books flight → hotel → charges the card. The charge fails, so it cancels the hotel, then the flight. The user isn't left with half a trip.

**How it works**
- Key for **AI agents** making tool calls across APIs that can't share one transaction.
- Orchestration (a central coordinator such as Temporal) vs choreography (services react to events).
- Steps must be **idempotent**; persist saga state; put irreversible steps (payment, email) last, behind confirmation.

> **Say it:** "Agent workflows are sagas: idempotent steps, a compensation per step, a durable orchestrator, and irreversible actions last."


<p class="nav">← Previous: <a href="06-cqrs.md">6. CQRS (Command Query Responsibility Segregation)</a> &nbsp;|&nbsp; Next: <a href="08-prompt-injection.md">8. The 4 Types of Prompt Injection</a> →</p>

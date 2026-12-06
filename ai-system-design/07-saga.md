# 7. Saga Pattern

<p class="crumb">AI System Design: Patterns for Production · Part 3: Staying Up Under Load · Chapter 7 of 12 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Saga, Idempotency.
>
> **Recap from earlier chapters:** [CQRS (Command Query Responsibility Segregation)](06-cqrs.md) (ch. 6)
>
> **Used here before its own chapter (quick explainer):**
> - **Prompt injection**, explained fully in [ch. 8](08-prompt-injection.md): untrusted text (a user, a web page, a document) that the model mistakes for instructions.
<!-- /terms -->



**Concept.** A multi-step transaction across services where every step has an **undo** (compensating action). If a step fails, run the undos in reverse.

<!-- why -->
**Why "saga".** From a 1987 database paper: a long-lived transaction told as a sequence of smaller steps, like chapters of a long story (a saga).


![](diagrams/saga.png)

**Simple example.** A travel agent AI books flight → hotel → charges the card. The charge fails, so it cancels the hotel, then the flight. The user isn't left with half a trip.

**How it works**
- Key for **AI agents** making tool calls across APIs that can't share one transaction.
- Orchestration (a central coordinator such as Temporal) vs choreography (services react to events).
- Steps must be **idempotent**; persist saga state; put irreversible steps (payment, email) last, behind confirmation.

> **Say it:** "Agent workflows are sagas: idempotent steps, a compensation per step, a durable orchestrator, and irreversible actions last."



<!-- deep -->

## Going deeper

### Orchestration vs choreography
| | Orchestration | Choreography |
|---|---|---|
| Control | Central coordinator tells each service what to do | Services react to each other's events |
| Visibility | Easy to see the state of the whole flow | Hard to trace |
| Coupling | Coordinator knows all steps | Looser |
| Tools | Temporal, AWS Step Functions, durable workflow engines | Kafka/event bus |
| AI agents | ✅ Usually this (agent loop = orchestrator) | Rare |

### Failure modes
| Failure | Fix |
|---|---|
| Retry charges the card twice | **Idempotency keys** on every side-effecting call |
| Compensation itself fails | Retry compensations; alert; manual queue |
| Orchestrator crashes mid-saga | Persist state after each step (durable execution) |
| Step can't be undone (email sent) | Put it last; or require human approval before it |
| LLM (Large Language Model) agent hallucinates a tool call | Validate arguments against schema and policy before executing |

### Interviewer follow-ups
- **"Why not a distributed transaction (2PC (Two-Phase Commit))?"** External APIs (payments, airlines, email) don't support it, it holds locks across slow calls, and it's fragile. Sagas accept temporary inconsistency in exchange for availability.
- **"How do agents fit?"** Each tool call is a saga step: validate, execute with an idempotency key, record the result, define the undo. Durable workflow engines let long agent tasks survive restarts.

### Terms explained

**Compensating action.** A business-level undo, not a database rollback. "Cancel the hotel booking" compensates "book hotel". Some can't fully undo (a cancellation fee), so design for that.

**Idempotency key.** A unique ID sent with a request (e.g. `charge-order-123`). If the same request arrives twice (a retry), the server recognises the key and doesn't charge twice.

**Durable execution (Temporal, Step Functions).** The workflow engine records every completed step. If the process crashes, it restarts from the last completed step instead of from the beginning, and won't repeat finished side effects.

**2PC (two-phase commit).** A protocol where all participants first "prepare" (lock and promise to commit), then all "commit" together. Works inside databases; impractical across external APIs.

<p class="nav">← Previous: <a href="06-cqrs.md">6. CQRS (Command Query Responsibility Segregation)</a> &nbsp;|&nbsp; Next: <a href="08-prompt-injection.md">8. The 4 Types of Prompt Injection</a> →</p>

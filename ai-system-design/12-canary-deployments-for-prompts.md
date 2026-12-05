# 12. Canary Deployments for Prompts

<p class="crumb">AI System Design: Patterns for Production · Part 5: Trust and Rollout · Chapter 12 of 12 · <a href="README.md">Index</a></p>

**Concept.** Treat a **prompt change like a code deploy**. Ship it to a small slice of traffic, compare metrics, expand or roll back.

![](diagrams/canary.png)

**Simple example.** "Be more concise" looks great on 20 test questions. On a 5% canary, thumbs-down jumps from 4% to 9% because answers dropped needed steps. One-click rollback, and only 5% of users were affected.

**How it works**
- Version prompts; log the prompt ID on every request.
- Offline eval → shadow mode → canary 5% → 25% → 50% → 100%.
- Watch feedback, LLM-judge scores, refusal rate, latency, tokens (cost).
- Same for model upgrades and retrieval config changes. Use sticky user assignment.

> **Say it:** "Every prompt, model or retrieval change goes through offline evals, then a canary with auto-rollback on quality and cost."



<!-- deep -->

## Going deeper

### Rollout ladder with gates
| Stage | Traffic | Gate to pass |
|---|---|---|
| Offline eval | 0% | Golden set metrics ≥ baseline; no safety regressions |
| Shadow | 0% shown (both run) | LLM-judge preference ≥ 50% vs old; latency and cost OK |
| Canary | 1-5% | Thumbs-down, escalations, errors not worse (statistically) |
| Ramp | 25% → 50% | Same metrics, more traffic for significance |
| Full | 100% | Keep old version ready for instant rollback |

### Failure modes
| Failure | Fix |
|---|---|
| Not enough traffic to see a difference | Longer canary, bigger slice, or rely more on offline/shadow evals |
| Users flip between versions mid-conversation | Sticky assignment by user or session ID |
| Prompt change silently raises cost | Track tokens per request as a gate |
| Model provider silently updates the model | Pin model versions; re-run evals when versions change |
| Rollback impossible (prompt not versioned) | Prompt registry; every request logs prompt ID + model ID |

### Interviewer follow-ups
- **"Canary vs A/B test?"** A canary is about safety (catch regressions early with a small blast radius); an A/B test is about measuring which variant is better with statistical power. You often canary first, then A/B.
- **"What do you log to make rollbacks and debugging possible?"** Prompt version, model version, retrieval config version, request/response, tokens, latency, and user feedback, all tied to a request ID.

<p class="nav">← Previous: <a href="11-conformal-prediction.md">11. Conformal Prediction</a></p>

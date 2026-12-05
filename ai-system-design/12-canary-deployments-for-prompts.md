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


<p class="nav">← Previous: <a href="11-conformal-prediction.md">11. Conformal Prediction</a></p>

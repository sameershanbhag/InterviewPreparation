# 5. Bulkhead Pattern

<p class="crumb">AI System Design: Patterns for Production · Part 3: Staying Up Under Load · Chapter 5 of 12 · <a href="README.md">Index</a></p>

**Concept.** Split resources into **isolated pools** (like watertight compartments in a ship) so one failing dependency can't sink everything.

![](diagrams/bulkhead.png)

**Simple example.** LLM, embeddings and reranker share 50 connections. The reranker hangs, so all 50 get stuck and chat dies too. With bulkheads the reranker has its own 5, which fill up and fail fast; you skip reranking and chat keeps working.

**How it works**
- Isolate by dependency, tenant (noisy neighbours) and priority (paid vs free).
- Separate thread/connection pools, queues or GPU pools.
- Pair with timeouts and circuit breakers.

> **Say it:** "Each dependency gets its own pool, timeout and circuit breaker. If the reranker degrades we skip it instead of taking chat down."


<p class="nav">← Previous: <a href="04-backpressure.md">4. Backpressure</a> &nbsp;|&nbsp; Next: <a href="06-cqrs.md">6. CQRS (Command Query Responsibility Segregation)</a> →</p>

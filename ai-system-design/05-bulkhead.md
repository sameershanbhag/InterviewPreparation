# 5. Bulkhead Pattern

<p class="crumb">AI System Design: Patterns for Production · Part 3: Staying Up Under Load · Chapter 5 of 12 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Bulkhead, Circuit breaker.
>
> **Recap from earlier chapters:** [Backpressure / rate limits](04-backpressure.md) (ch. 4)
>
> **Used here before its own chapter (quick explainer):**
> - **CQRS (Command Query Responsibility Segregation)**, explained fully in [ch. 6](06-cqrs.md): separate the write side (source of truth) from read-optimised copies such as search indexes.
> - **Embedding** ([RAG book ch. 3](../rag/03-embeddings-and-vector-dbs.md)): a list of numbers representing a text's meaning; similar meanings get nearby vectors ("reset password" ≈ "account recovery").
> - **Reranking** ([RAG book ch. 12](../rag/12-reranking.md)): a second pass that re-scores the top ~50 results with a cross-encoder and keeps the best ~5.
<!-- /terms -->



**Concept.** Split resources into **isolated pools** (like watertight compartments in a ship) so one failing dependency can't sink everything.

<!-- why -->
**Why "bulkhead".** Ships are divided by watertight walls called bulkheads; if one compartment floods, the others stay dry and the ship floats.


![](diagrams/bulkhead.png)

**Simple example.** LLM (Large Language Model), embeddings and reranker share 50 connections. The reranker hangs, so all 50 get stuck and chat dies too. With bulkheads the reranker has its own 5, which fill up and fail fast; you skip reranking and chat keeps working.

**How it works**
- Isolate by dependency, tenant (noisy neighbours) and priority (paid vs free).
- Separate thread/connection pools, queues or GPU pools.
- Pair with timeouts and circuit breakers.

> **Say it:** "Each dependency gets its own pool, timeout and circuit breaker. If the reranker degrades we skip it instead of taking chat down."



<!-- deep -->

## Going deeper

### Circuit breaker (always mentioned with bulkheads)
States: **Closed** (normal) → too many failures → **Open** (fail fast, don't call) → after a cooldown → **Half-open** (let a few test calls through) → success → Closed.
Example: reranker failing 50% of calls over 30 s → open for 60 s → serve un-reranked results meanwhile.

### Sizing a bulkhead (Little's Law)
Concurrency needed ≈ throughput × latency. Reranker: 100 req/s × 0.15 s = 15 concurrent calls → pool of ~20. LLM: 20 req/s × 4 s = 80 concurrent → pool of ~100.

### Failure modes
| Failure | Fix |
|---|---|
| Pools too small, so healthy traffic is rejected | Size with Little's Law + headroom; monitor rejection rate |
| Shared downstream behind separate pools (same DB) | Bulkhead at the real shared resource too |
| No timeout, so a pool fills with stuck calls | Timeouts on every call, shorter than the user's patience |

### Interviewer follow-ups
- **"Bulkhead vs circuit breaker?"** Bulkhead limits *how much* of your capacity one dependency can consume; a circuit breaker stops calling a dependency that's failing. Use both.
- **"Where else would you bulkhead in an AI system?"** Separate GPU pools for interactive vs batch inference; separate ingestion workers from query serving; per-tenant pools for big customers.

### Terms explained

**Connection / thread pool.** A fixed set of reusable connections or workers. If all are busy, new requests wait or are rejected. A bulkhead is simply *one pool per dependency* instead of one shared pool.

**Little's Law.** Average items in a system = arrival rate × average time each spends there. Used to size pools: 100 requests/s × 0.15 s each = 15 in flight on average.

**Timeout.** The maximum time you'll wait for a call. Without one, a hung dependency holds a pool slot forever.

<p class="nav">← Previous: <a href="04-backpressure.md">4. Backpressure</a> &nbsp;|&nbsp; Next: <a href="06-cqrs.md">6. CQRS (Command Query Responsibility Segregation)</a> →</p>

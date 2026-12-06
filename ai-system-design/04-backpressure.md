# 4. Backpressure

<p class="crumb">AI System Design: Patterns for Production · Part 3: Staying Up Under Load · Chapter 4 of 12 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Backpressure / rate limits.
>
> **Recap from earlier chapters:** [Speculative decoding](03-speculative-decoding.md) (ch. 3)
>
> **Used here before its own chapter (quick explainer):**
> - **Bulkhead**, explained fully in [ch. 5](05-bulkhead.md): separate resource pools per dependency so one failure can't exhaust everything.
> - **Circuit breaker**, explained fully in [ch. 5](05-bulkhead.md): stop calling a failing dependency for a while and fail fast instead.
> - **Embedding** ([RAG book ch. 3](../rag/03-embeddings-and-vector-dbs.md)): a list of numbers representing a text's meaning; similar meanings get nearby vectors ("reset password" ≈ "account recovery").
<!-- /terms -->



**Concept.** When requests arrive faster than you can process them, push back ("slow down") instead of accepting everything until you crash.

<!-- why -->
**Why "backpressure".** From fluid pipes: when flow is blocked downstream, pressure pushes back up the pipe. In software the slow consumer pushes back on the fast producer.


![](diagrams/backpressure.png)

**Simple example.** A launch sends 10,000 req/s to an LLM (Large Language Model) service that handles 500. Without backpressure, an unbounded queue grows and *everything* times out. With it, 500 get served and the rest get `429 Retry-After` or a cheaper model.

**How it works**
- Bounded queues, rate limits per user/tenant (count **tokens**, not just requests), load shedding, graceful degradation.
- Clients retry with **exponential backoff + jitter** to avoid a thundering herd.
- Also applies to ingestion: embedding workers pull at the rate the API allows.

> **Say it:** "Bounded queue plus per-tenant token rate limits; return 429 when full and degrade to a smaller model before failing."



<!-- deep -->

## Going deeper

### Rate limiting algorithms (know at least two)
| Algorithm | How | Good for |
|---|---|---|
| **Token bucket** | Bucket refills at rate r, holds up to b; each request spends tokens | Allows short bursts; most common |
| **Leaky bucket** | Requests drain at a fixed rate | Smooth output rate |
| **Fixed window** | N requests per minute | Simple, bursty at window edges |
| **Sliding window** | Rolling count | Fairer, slightly more costly |

For LLMs, spend tokens in the bucket by **LLM tokens** (input + estimated output), not request count.

### Worked example
Provider limit: 2M tokens/minute. Average request: 4k input + 500 output = 4.5k tokens → ~440 requests/minute max. Set your own limit at ~80% (350/min) to leave headroom for retries, queue the rest up to 30 s, then return 429.

### Failure modes
| Failure | Fix |
|---|---|
| Retry storms after an outage | Exponential backoff with full jitter; cap retries; circuit breaker |
| One tenant uses all capacity | Per-tenant quotas + fair queuing |
| Queue hides overload until timeouts | Bounded queue + queue-time SLO (Service Level Objective); shed early |
| Upstream 429s from the LLM provider | Respect Retry-After; spread across regions/providers; request quota increases |

### Interviewer follow-ups
- **"What do you return when overloaded?"** 429 with Retry-After for API clients; for users, a degraded answer (smaller model, cached answer) or a friendly "busy, retrying" with automatic retry.
- **"Priority?"** Separate queues: interactive > batch; paid > free. Shed batch first.

### Terms explained

**Token bucket, step by step.** A bucket holds up to 100 tokens and refills 10 per second. Each request removes tokens (for LLMs, its estimated LLM-token cost). If the bucket is empty, reject or queue. This allows a burst of up to 100 at once, then a steady 10/s.

**Exponential backoff with jitter.** After a failure wait 1 s, then 2 s, 4 s, 8 s (doubling), but pick a *random* time between 0 and that value ("full jitter"). Without the randomness, 10,000 clients all retry at the same instant and knock the server over again.

**Load shedding.** Deliberately dropping some requests (lowest priority first) when overloaded, so the rest succeed.

**Graceful degradation.** Serve a cheaper, slightly worse response instead of an error: a smaller model, a cached answer, search results without a generated summary.

<p class="nav">← Previous: <a href="03-speculative-decoding.md">3. Speculative Decoding</a> &nbsp;|&nbsp; Next: <a href="05-bulkhead.md">5. Bulkhead Pattern</a> →</p>

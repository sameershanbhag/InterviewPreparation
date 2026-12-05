# 4. Backpressure

<p class="crumb">AI System Design: Patterns for Production · Part 3: Staying Up Under Load · Chapter 4 of 12 · <a href="README.md">Index</a></p>

**Concept.** When requests arrive faster than you can process them, push back ("slow down") instead of accepting everything until you crash.

![](diagrams/backpressure.png)

**Simple example.** A launch sends 10,000 req/s to an LLM service that handles 500. Without backpressure, an unbounded queue grows and *everything* times out. With it, 500 get served and the rest get `429 Retry-After` or a cheaper model.

**How it works**
- Bounded queues, rate limits per user/tenant (count **tokens**, not just requests), load shedding, graceful degradation.
- Clients retry with **exponential backoff + jitter** to avoid a thundering herd.
- Also applies to ingestion: embedding workers pull at the rate the API allows.

> **Say it:** "Bounded queue plus per-tenant token rate limits; return 429 when full and degrade to a smaller model before failing."


<p class="nav">← Previous: <a href="03-speculative-decoding.md">3. Speculative Decoding</a> &nbsp;|&nbsp; Next: <a href="05-bulkhead.md">5. Bulkhead Pattern</a> →</p>

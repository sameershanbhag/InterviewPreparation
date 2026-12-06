# 1. AI System Design Framework

<p class="crumb">AI System Design: Patterns for Production · Part 1: The Framework · Chapter 1 of 12 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Latency percentiles (p50 / p95 / p99), TTFT (Time To First Token), QPS (Queries Per Second), Cost per query.
>
> **Used here before its own chapter (quick explainer):**
> - **Prefix caching**, explained fully in [ch. 2](02-prefix-caching.md): reuse the computed state for an identical prompt beginning (e.g. the system prompt) across requests.
> - **Speculative decoding**, explained fully in [ch. 3](03-speculative-decoding.md): a small model guesses several tokens and the big model checks them in one pass; same output, faster.
> - **Backpressure / rate limits**, explained fully in [ch. 4](04-backpressure.md): pushing back (e.g. HTTP 429) when overloaded instead of queueing forever.
> - **Bulkhead**, explained fully in [ch. 5](05-bulkhead.md): separate resource pools per dependency so one failure can't exhaust everything.
> - **Saga**, explained fully in [ch. 7](07-saga.md): a multi-step process where each step has an undo, run in reverse if a later step fails.
> - **Prompt injection**, explained fully in [ch. 8](08-prompt-injection.md): untrusted text (a user, a web page, a document) that the model mistakes for instructions.
> - **PII (Personally Identifiable Information)**, explained fully in [ch. 9](09-differential-privacy.md): personally identifiable information: names, emails, card numbers and so on.
> - **Canary rollout**, explained fully in [ch. 12](12-canary-deployments-for-prompts.md): ship a change to a small slice of traffic first, compare metrics, then expand or roll back.
> - **Fine-tuning** ([RAG book ch. 1](../rag/01-rag-in-one-page.md)): further training a model on your own examples so its weights change (good for style, bad for changing facts).
> - **Chunk / chunking** ([RAG book ch. 2](../rag/02-extraction-and-chunking.md)): splitting documents into small pieces (e.g. ~500 tokens) that can be searched and pasted into a prompt.
> - **Embedding** ([RAG book ch. 3](../rag/03-embeddings-and-vector-dbs.md)): a list of numbers representing a text's meaning; similar meanings get nearby vectors ("reset password" ≈ "account recovery").
> - **Vector database** ([RAG book ch. 3](../rag/03-embeddings-and-vector-dbs.md)): a database that stores embeddings and finds the nearest ones to a query vector.
> - **Hybrid search** ([RAG book ch. 9](../rag/09-hybrid-search-rrf.md)): run keyword (BM25) and vector search side by side and merge the results.
> - **Query rewriting** ([RAG book ch. 10](../rag/10-query-techniques.md)): turn a follow-up like "what about annual?" into a standalone search query.
> - **Reranking** ([RAG book ch. 12](../rag/12-reranking.md)): a second pass that re-scores the top ~50 results with a cross-encoder and keeps the best ~5.
> - **Grounding** ([RAG book ch. 14](../rag/14-prompt-assembly.md)): instructing and checking that the answer uses only the provided documents.
> - **Golden set** ([RAG book ch. 15](../rag/15-rag-evaluation.md)): a fixed set of test questions with known correct sources/answers, used to score every change.
> - **LLM-as-judge** ([RAG book ch. 15](../rag/15-rag-evaluation.md)): using a strong LLM with a rubric to grade answers at scale.
> - **ACL (Access Control List) filtering** ([RAG book ch. 16](../rag/16-design-a-production-rag.md)): access-control lists on each chunk, used as a search filter so users only retrieve what they may see.
> - **CDC (Change Data Capture)** ([RAG book ch. 16](../rag/16-design-a-production-rag.md)): change data capture: listen to a source's change log so only edited documents get re-indexed.
<!-- /terms -->



**Concept.** An 8-step checklist to structure any "design an AI system" answer, so you don't jump straight to "I'd use GPT and Pinecone".

![](diagrams/framework.png)

**Simple example.** "Design an HR question bot." Don't start with the model. Start with: who asks, how many a day, how fresh must answers be, and can every employee see every document?

**The 8 steps**
1. **Clarify:** users, scale (QPS (Queries Per Second), corpus size), latency, cost of a wrong answer, freshness, access control.
2. **Data:** sources, extraction, chunking, permissions.
3. **Retrieval:** hybrid search, reranking, query rewriting.
4. **Model:** which model, routing, prompting vs fine-tuning.
5. **Serving:** latency and cost (caching, speculative decoding).
6. **Reliability:** backpressure, bulkheads, fallbacks.
7. **Safety:** prompt injection, privacy, guardrails.
8. **Eval and rollout:** golden set, online metrics, canary.

**45-minute pacing:** 5 min clarify, 5 min high-level diagram, 20 min deep dive (usually retrieval + eval), 10 min scale/safety/cost, 5 min trade-offs.

> **Say it:** "I'll pin down scale, latency, risk, freshness and access control first, then split the design into an offline ingestion pipeline and an online query pipeline."



<!-- deep -->

## Going deeper

### System metrics explained (with numbers)

**Latency percentiles: p50, p95, p99.** Sort all request times from fastest to slowest; p95 is the value that 95% of requests beat.
*Example:* 20 requests took (seconds): 0.8, 0.9, 0.9, 1.0, 1.0, 1.1, 1.1, 1.2, 1.2, 1.3, 1.3, 1.4, 1.5, 1.5, 1.6, 1.7, 1.9, 2.2, 3.0, 7.5.
- **p50 (median)** = about 1.3 s: half the users wait less than this.
- **p95** = about 3.0 s (the 19th of 20): only 1 in 20 requests is slower.
- **Average** = 1.7 s, pulled up by the single 7.5 s outlier, so it describes nobody's experience.
- *Why it matters:* SLAs (Service Level Agreements) are written on p95/p99 because the slow tail is what users complain about. At 1M requests a day, a bad p99 means 10,000 bad experiences.

**TTFT (Time To First Token) vs total latency.** TTFT is how long until the first word appears; total latency is until the last word.
*Example:* TTFT 0.8 s, then 400 tokens at 80 tokens/s = 5 s more → total 5.8 s. With streaming, users feel ~0.8 s; without streaming they stare at a spinner for 5.8 s.
- *Why it matters:* prompt length, retrieval and reranking drive TTFT; output length and model speed drive the rest. Different fixes for each.

**QPS (Queries Per Second).** *Example:* 2M questions a day ÷ 86,400 s ≈ **23 QPS average**; traffic is peaky, so plan for 2-3× → design for ~60-70 QPS.
- *Why it matters:* QPS × tokens per request tells you GPU or API capacity and rate limits; QPS × latency tells you how many requests are in flight at once (Little's Law): 60 QPS × 3 s = 180 concurrent requests.

**Cost per query.** (input tokens × input price) + (output tokens × output price).
*Example:* 4,000 input + 400 output tokens at $3 / $15 per million tokens = $0.012 + $0.006 = **$0.018**. × 2M queries a day = **$36,000 a day**, so caching and model routing are worth real engineering time.

**Error rate and availability.** *Example:* 99.9% availability allows ~43 minutes of downtime a month; 1% LLM provider errors at 60 QPS is 36 failed requests a minute without retries.

### Clarifying questions, with why each one matters
| Question | If the answer is... | Design changes to... |
|---|---|---|
| How costly is a wrong answer? | High (medical, legal, finance) | Strict grounding, citations, human review, abstention |
| QPS and latency target? | 1,000 QPS, < 1 s | Caching, smaller models, streaming, no multi-step agents |
| How fresh must data be? | Minutes | Streaming ingestion (CDC (Change Data Capture)), not nightly batch |
| Who can see what? | Per-team permissions | ACL-filtered retrieval, per-tenant isolation |
| Is there labelled data? | Yes, lots | Fine-tuning or trained classifiers become viable |
| Budget? | Tight | Model routing, caching, open-weight models |
| Actions or just answers? | Takes actions (refunds, emails) | Tool permissions, sagas, human approval |

### Common traps in AI design interviews
- Jumping to "use GPT + Pinecone" without requirements.
- No evaluation plan (the most common reason candidates get marked down).
- Ignoring cost: an LLM (Large Language Model) call per request at 1,000 QPS is a real bill. Estimate it.
- Treating the LLM as reliable: no timeouts, fallbacks or guardrails.
- Forgetting data: where it comes from, how it's cleaned, who's allowed to see it.
- Over-engineering with agents when a single retrieval + generation call works.

### Build vs buy (you'll be asked)
| Component | Default | Build when |
|---|---|---|
| LLM | API (fast to start) | Data can't leave, huge volume, need custom latency/cost → self-host open weights |
| Embeddings | API or open model | Domain needs fine-tuning |
| Vector DB | Managed or pgvector | Extreme scale or special constraints |
| Evals | Open tools (Ragas, DeepEval) + your golden set | Always own the golden set |

### Interviewer follow-ups
- **"How would you make this 10× cheaper?"** Cache (prefix + semantic), route easy queries to small models, cut tokens (fewer, better chunks; shorter prompts), batch offline work, consider self-hosting at high steady volume.
- **"What would you monitor on day 1?"** Latency p50/p95, error rate, cost per request, user feedback rate, guardrail triggers, retrieval scores, and a sampled LLM-judge quality score.

### Terms explained

**QPS / p95 latency.** QPS = queries per second. p95 latency = 95% of requests finish faster than this; it captures the slow tail that averages hide.

**Model routing.** A cheap classifier decides which model handles each request (small for easy, large for hard). Often cuts cost 50%+ with little quality loss.

**Golden set.** A fixed, labelled set of test questions with correct answers or sources, used to score every change. Think of it as unit tests for an AI system.

**Guardrails.** Checks before and after the model: input filters (injection, PII (Personally Identifiable Information), off-topic), output filters (toxicity, leaked secrets, unsupported claims).

<p class="nav">Next: <a href="02-prefix-caching.md">2. Prefix Caching</a> →</p>

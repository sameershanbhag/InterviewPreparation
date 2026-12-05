# 1. AI System Design Framework

<p class="crumb">AI System Design: Patterns for Production · Part 1: The Framework · Chapter 1 of 12 · <a href="README.md">Index</a></p>

**Concept.** An 8-step checklist to structure any "design an AI system" answer, so you don't jump straight to "I'd use GPT and Pinecone".

![](diagrams/framework.png)

**Simple example.** "Design an HR question bot." Don't start with the model. Start with: who asks, how many a day, how fresh must answers be, and can every employee see every document?

**The 8 steps**
1. **Clarify:** users, scale (QPS, corpus size), latency, cost of a wrong answer, freshness, access control.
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

### Clarifying questions, with why each one matters
| Question | If the answer is... | Design changes to... |
|---|---|---|
| How costly is a wrong answer? | High (medical, legal, finance) | Strict grounding, citations, human review, abstention |
| QPS and latency target? | 1,000 QPS, < 1 s | Caching, smaller models, streaming, no multi-step agents |
| How fresh must data be? | Minutes | Streaming ingestion (CDC), not nightly batch |
| Who can see what? | Per-team permissions | ACL-filtered retrieval, per-tenant isolation |
| Is there labelled data? | Yes, lots | Fine-tuning or trained classifiers become viable |
| Budget? | Tight | Model routing, caching, open-weight models |
| Actions or just answers? | Takes actions (refunds, emails) | Tool permissions, sagas, human approval |

### Common traps in AI design interviews
- Jumping to "use GPT + Pinecone" without requirements.
- No evaluation plan (the most common reason candidates get marked down).
- Ignoring cost: an LLM call per request at 1,000 QPS is a real bill. Estimate it.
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

**Guardrails.** Checks before and after the model: input filters (injection, PII, off-topic), output filters (toxicity, leaked secrets, unsupported claims).

<p class="nav">Next: <a href="02-prefix-caching.md">2. Prefix Caching</a> →</p>

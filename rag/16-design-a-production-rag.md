# 16. "Design a Production RAG System": The Answer

<p class="crumb">RAG: From Basics to Production · Part 7: Production and the Interview · Chapter 16 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** ACL (Access Control List) filtering, CDC (Change Data Capture), Semantic cache.
>
> **Recap from earlier chapters:** [RAG (Retrieval-Augmented Generation)](01-rag-in-one-page.md) (ch. 1) · [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Embedding](03-embeddings-and-vector-dbs.md) (ch. 3) · [Cosine similarity](03-embeddings-and-vector-dbs.md) (ch. 3) · [Quantization](03-embeddings-and-vector-dbs.md) (ch. 3) · [HNSW (Hierarchical Navigable Small World)](07-hnsw-graph-index.md) (ch. 7) · [Hybrid search](09-hybrid-search-rrf.md) (ch. 9) · [RRF (Reciprocal Rank Fusion)](09-hybrid-search-rrf.md) (ch. 9) · [Query rewriting](10-query-techniques.md) (ch. 10) · [Cross-encoder](11-bi-encoder-vs-cross-encoder.md) (ch. 11) · [Reranking](12-reranking.md) (ch. 12) · [Grounding](14-prompt-assembly.md) (ch. 14) · [Recall@k](15-rag-evaluation.md) (ch. 15) · [Faithfulness / groundedness](15-rag-evaluation.md) (ch. 15) · [Golden set](15-rag-evaluation.md) (ch. 15)
>
> **Used here before its own chapter (quick explainer):**
> - **Prefix caching** ([AI System Design ch. 2](../ai-system-design/02-prefix-caching.md)): reuse the computed state for an identical prompt beginning (e.g. the system prompt) across requests.
> - **Backpressure / rate limits** ([AI System Design ch. 4](../ai-system-design/04-backpressure.md)): pushing back (e.g. HTTP 429) when overloaded instead of queueing forever.
> - **Bulkhead** ([AI System Design ch. 5](../ai-system-design/05-bulkhead.md)): separate resource pools per dependency so one failure can't exhaust everything.
> - **Prompt injection** ([AI System Design ch. 8](../ai-system-design/08-prompt-injection.md)): untrusted text (a user, a web page, a document) that the model mistakes for instructions.
> - **PII (Personally Identifiable Information)** ([AI System Design ch. 9](../ai-system-design/09-differential-privacy.md)): personally identifiable information: names, emails, card numbers and so on.
> - **Canary rollout** ([AI System Design ch. 12](../ai-system-design/12-canary-deployments-for-prompts.md)): ship a change to a small slice of traffic first, compare metrics, then expand or roll back.
> - **Latency percentiles (p50 / p95 / p99)** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): p95 = 95% of requests are faster than this value. Example: 100 requests; sort their times; the 95th one took 2.8 s → p95 = 2.8 s. Averages hide slow outliers, percentiles show what unlucky users feel.
> - **TTFT (Time To First Token)** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): time from sending a request until the first word of the answer appears. Example: 0.9 s TTFT, then streaming; users perceive this as the response time.
> - **QPS (Queries Per Second)** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): how many requests arrive per second. Example: 4.3M requests a day ≈ 50 QPS on average; peaks are often 2-3× that.
<!-- /terms -->



![](diagrams/prod_rag.png)

**1. Clarify (with numbers).** Users, corpus size, QPS (Queries Per Second), p95 latency, freshness, **access control**, risk, budget. Assume e.g. 5M pages, 50 QPS, p95 < 3 s streamed, searchable within 15 min, per-department permissions.

**2. Two planes.** Async **ingestion** (connectors → queue → parse/chunk/embed workers → indexes, with a DLQ (Dead-Letter Queue)) and sync **query** (gateway → guardrails → cache → rewrite → hybrid retrieve with ACL (Access Control List) filter → RRF (Reciprocal Rank Fusion) → rerank → grounded prompt → streamed LLM (Large Language Model) → output checks).

**3. Ingestion.** Layout-aware parsing; heading-aware chunks + metadata (source, date, **ACL groups**); **incremental updates** (hash chunks, re-embed only changes, delete stale); dedup; **embedding versioning** (blue/green index).

**4. Retrieval.** **Router** (does this even need retrieval? SQL tool? agent?) → hybrid with **ACL pre-filtering** → RRF → cross-encoder rerank → top 5.

**5. Generation.** Static-first prompt (prefix cache), grounding rule, citations, **model routing** (small vs large), streaming.

**6. Scale and cost.** Latency budget: rewrite 250 ms, retrieval 100 ms, rerank 150 ms, first token ~600 ms, so ~1-1.5 s to first token. Semantic cache, quantized vectors, sharding by tenant.

**7. Reliability.** Backpressure, bulkheads, fallbacks (reranker down → skip it; LLM down → backup model).

**8. Safety.** Injection via documents, PII (Personally Identifiable Information), audit logs.

**9. Eval and rollout.** Golden set (Recall@k, faithfulness), online feedback, canary every change, failed-query triage loop.

> **60-second version:** "Async ingestion with layout-aware parsing, metadata and ACLs, versioned embeddings into a hybrid index updated by CDC (Change Data Capture). Query path: auth and rate limits, guardrails, cache, rewrite, hybrid retrieval with permission filters, RRF, rerank, grounded cited prompt, routed model. Backpressure and fallbacks for reliability; golden-set evals and canaries for quality."



<!-- deep -->

## Going deeper

### Back-of-envelope you should do out loud
- **Corpus:** 5M pages × ~2 chunks/page = 10M chunks.
- **Vectors:** 10M × 1,024 dims × 4 bytes ≈ 40 GB, plus HNSW (Hierarchical Navigable Small World) ≈ 50-60 GB → 2-3 nodes or int8 quantization (~10-15 GB).
- **Ingestion embedding cost:** 10M chunks × 500 tokens = 5B tokens, a one-off backfill, then only changed chunks.
- **Query load:** 50 QPS peak × ~5k input tokens ≈ 250k tokens/s into the LLM at peak. This drives model choice, caching and rate limits.
- **Monthly LLM cost:** (input tokens × input price + output tokens × output price) × queries per month. Then show how caching and routing cut it.

### Hard follow-ups and strong answers
- **"A document was deleted for legal reasons. How do you make sure it's gone?"** Delete by doc_id from vector and keyword indexes and the doc store, purge caches (semantic cache too), and verify with a search. Keep an audit log. Plan for this from day one by storing doc_id on every chunk.
- **"Answers are stale after a policy update."** Check the CDC pipeline lag; show `updated_at` in citations; filter superseded versions; set and monitor a freshness SLA (Service Level Agreement) (e.g. 95% of edits searchable in 15 minutes).
- **"Users complain answers are wrong, but evals look fine."** The golden set is stale or unrepresentative. Sample failing production queries, triage them, and add them to the golden set.
- **"Latency is 6 s, target is 2 s."** Profile each stage. Usual wins: skip rewriting when there's no history, parallelise searches, a smaller reranker or fewer candidates, prefix caching, a smaller model for simple queries, and streaming.
- **"How do you scale to 100 tenants?"** Namespace per large tenant, a tenant_id filter for small ones, per-tenant rate limits and bulkheads, per-tenant eval sets for big customers.
- **"How do you stop one user seeing another department's documents?"** ACLs stored per chunk, synced from the source system, and enforced as a filter inside retrieval from the user's identity token. Test it with adversarial queries.
- **"What would you build first in week 1?"** Ingestion for one source, hybrid retrieval + reranker, a basic grounded prompt with citations, and a 100-question golden set. Measure, then iterate.

### Production gotchas
- Embedding API rate limits during the backfill: queue + backpressure.
- Duplicate documents across sources (same PDF in SharePoint and Drive): dedup by content hash.
- PDF parser upgrades change chunk boundaries: version the pipeline and re-ingest deliberately.
- Cache invalidation: a semantic cache can serve an answer built from a since-deleted doc. Key the cache by doc versions or keep the TTL (Time To Live) short.
- Observability: log query, rewrite, retrieved IDs with scores, prompt version, model, tokens and latency per request. You can't debug what you didn't log.

### Terms explained

**CDC (Change Data Capture).** Instead of re-reading the whole source every night, listen to its change log (database binlog, webhooks, change feeds). Every insert/update/delete becomes an event, so only changed documents get re-processed. Tools: Debezium, cloud change streams, SaaS webhooks.

**DLQ (dead-letter queue).** Where messages go after failing N times (e.g. a corrupt PDF). Stops one bad file blocking the pipeline; someone inspects and replays them later.

**Semantic cache.** Store (question embedding → answer). For a new question, if a cached question is very similar (cosine > ~0.95) and the source docs haven't changed, return the cached answer. *Risk:* "refund for Basic" and "refund for Pro" can look 0.96 similar but need different answers, so set the threshold carefully and include key entities in the cache key.

**Model routing.** A small classifier (or a cheap LLM) labels each query easy/hard. Easy → small fast model; hard → large model. *Example:* "What's the office address?" → small model; "Compare these two contracts' liability clauses" → large model.

<p class="nav">← Previous: <a href="15-rag-evaluation.md">15. RAG Evaluation</a> &nbsp;|&nbsp; Next: <a href="17-what-most-candidates-miss.md">17. What Most Candidates Miss (gaps from your chat)</a> →</p>

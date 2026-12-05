# 14. "Design a Production RAG System": The Answer

<p class="crumb">RAG: From Basics to Production · Part 6: Production and the Interview · Chapter 14 of 17 · <a href="README.md">Index</a></p>

![](diagrams/prod_rag.png)

**1. Clarify (with numbers).** Users, corpus size, QPS, p95 latency, freshness, **access control**, risk, budget. Assume e.g. 5M pages, 50 QPS, p95 < 3 s streamed, searchable within 15 min, per-department permissions.

**2. Two planes.** Async **ingestion** (connectors → queue → parse/chunk/embed workers → indexes, with a DLQ) and sync **query** (gateway → guardrails → cache → rewrite → hybrid retrieve with ACL filter → RRF → rerank → grounded prompt → streamed LLM → output checks).

**3. Ingestion.** Layout-aware parsing; heading-aware chunks + metadata (source, date, **ACL groups**); **incremental updates** (hash chunks, re-embed only changes, delete stale); dedup; **embedding versioning** (blue/green index).

**4. Retrieval.** **Router** (does this even need retrieval? SQL tool? agent?) → hybrid with **ACL pre-filtering** → RRF → cross-encoder rerank → top 5.

**5. Generation.** Static-first prompt (prefix cache), grounding rule, citations, **model routing** (small vs large), streaming.

**6. Scale and cost.** Latency budget: rewrite 250 ms, retrieval 100 ms, rerank 150 ms, first token ~600 ms, so ~1-1.5 s to first token. Semantic cache, quantized vectors, sharding by tenant.

**7. Reliability.** Backpressure, bulkheads, fallbacks (reranker down → skip it; LLM down → backup model).

**8. Safety.** Injection via documents, PII, audit logs.

**9. Eval and rollout.** Golden set (Recall@k, faithfulness), online feedback, canary every change, failed-query triage loop.

> **60-second version:** "Async ingestion with layout-aware parsing, metadata and ACLs, versioned embeddings into a hybrid index updated by CDC. Query path: auth and rate limits, guardrails, cache, rewrite, hybrid retrieval with permission filters, RRF, rerank, grounded cited prompt, routed model. Backpressure and fallbacks for reliability; golden-set evals and canaries for quality."


<p class="nav">← Previous: <a href="13-rag-evaluation.md">13. RAG Evaluation</a> &nbsp;|&nbsp; Next: <a href="15-what-most-candidates-miss.md">15. What Most Candidates Miss (gaps from your chat)</a> →</p>

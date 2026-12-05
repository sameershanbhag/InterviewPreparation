# 15. What Most Candidates Miss (gaps from your chat)

<p class="crumb">RAG: From Basics to Production · Part 6: Production and the Interview · Chapter 15 of 17 · <a href="README.md">Index</a></p>

| Gap | One-line answer |
|---|---|
| **Permission-aware retrieval** | Filter by ACL *inside* the search, never after, and never trust the model to hide things. |
| **Multi-tenancy** | Namespace or mandatory tenant_id filter per customer. |
| **Incremental indexing + deletes** | Hash chunks, re-embed only changes, tombstone deleted docs, nightly reconciliation. |
| **Embedding versioning** | New model = new index built in parallel, eval, switch alias. Never mix models. |
| **Dedup** | Near-duplicate detection so 40 copies of a template don't fill the top-k. |
| **Router** | Not every query needs retrieval (small talk, SQL questions, multi-step → agent). |
| **Latency budget** | State ms per stage; first token ~1-1.5 s. |
| **Cost estimate** | Tokens/query × QPS → monthly cost; caching and routing cut it. |
| **Golden set** | 200-500 real questions with correct chunks; retrieval and generation scored separately. |
| **Feedback loop** | Failed query → triage (retrieval? extraction? missing doc? generation?) → fix → add to golden set. |
| **Abstention** | Calibrated threshold or conformal prediction for "I don't know" or escalate. |
| **Fallbacks** | Reranker down → fused results; LLM down → backup; all down → search-results mode. |
| **Long context vs RAG** | Long context: simple for few docs, but costly, no ACLs, degrades with length. RAG wins at scale. |


<p class="nav">← Previous: <a href="14-design-a-production-rag.md">14. "Design a Production RAG System": The Answer</a> &nbsp;|&nbsp; Next: <a href="16-your-pipeline-fixes.md">16. Your Pipeline: What to Fix</a> →</p>

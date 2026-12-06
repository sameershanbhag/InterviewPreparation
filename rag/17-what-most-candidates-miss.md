# 17. What Most Candidates Miss (gaps from your chat)

<p class="crumb">RAG: From Basics to Production · Part 7: Production and the Interview · Chapter 17 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **Recap from earlier chapters:** [RAG (Retrieval-Augmented Generation)](01-rag-in-one-page.md) (ch. 1) · [Agentic retrieval](01-rag-in-one-page.md) (ch. 1) · [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Embedding](03-embeddings-and-vector-dbs.md) (ch. 3) · [VLM (Vision-Language Model)](05-charts-images-slides-scans.md) (ch. 5) · [ColPali (ColBERT + PaliGemma) / page-image retrieval](05-charts-images-slides-scans.md) (ch. 5) · [Reranking](12-reranking.md) (ch. 12) · [ColBERT (Contextualized Late interaction over BERT)](13-colbert-late-interaction.md) (ch. 13) · [Golden set](15-rag-evaluation.md) (ch. 15) · [ACL (Access Control List) filtering](16-design-a-production-rag.md) (ch. 16)
>
> **Used here before its own chapter (quick explainer):**
> - **PII (Personally Identifiable Information)** ([AI System Design ch. 9](../ai-system-design/09-differential-privacy.md)): personally identifiable information: names, emails, card numbers and so on.
> - **Calibration** ([AI System Design ch. 10](../ai-system-design/10-calibration.md)): making a model's stated confidence match how often it is actually right.
> - **Conformal prediction** ([AI System Design ch. 11](../ai-system-design/11-conformal-prediction.md)): output a set of answers guaranteed to contain the right one, e.g. 90% of the time.
> - **TTFT (Time To First Token)** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): time from sending a request until the first word of the answer appears. Example: 0.9 s TTFT, then streaming; users perceive this as the response time.
> - **QPS (Queries Per Second)** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): how many requests arrive per second. Example: 4.3M requests a day ≈ 50 QPS on average; peaks are often 2-3× that.
> - **Cost per query** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): (input tokens × input price + output tokens × output price) for one request. Example: 4,000 in + 400 out at $3 / $15 per million tokens = $0.012 + $0.006 = $0.018.
<!-- /terms -->



| Gap | One-line answer |
|---|---|
| **Permission-aware retrieval** | Filter by ACL (Access Control List) *inside* the search, never after, and never trust the model to hide things. |
| **Multi-tenancy** | Namespace or mandatory tenant_id filter per customer. |
| **Incremental indexing + deletes** | Hash chunks, re-embed only changes, tombstone deleted docs, nightly reconciliation. |
| **Embedding versioning** | New model = new index built in parallel, eval, switch alias. Never mix models. |
| **Dedup** | Near-duplicate detection so 40 copies of a template don't fill the top-k. |
| **Router** | Not every query needs retrieval (small talk, SQL questions, multi-step → agent). |
| **Latency budget** | State ms per stage; first token ~1-1.5 s. |
| **Cost estimate** | Tokens/query × QPS (Queries Per Second) → monthly cost; caching and routing cut it. |
| **Golden set** | 200-500 real questions with correct chunks; retrieval and generation scored separately. |
| **Feedback loop** | Failed query → triage (retrieval? extraction? missing doc? generation?) → fix → add to golden set. |
| **Abstention** | Calibrated threshold or conformal prediction for "I don't know" or escalate. |
| **Fallbacks** | Reranker down → fused results; LLM (Large Language Model) down → backup; all down → search-results mode. |
| **Long context vs RAG (Retrieval-Augmented Generation)** | Long context: simple for few docs, but costly, no ACLs, degrades with length. RAG wins at scale. |



<!-- deep -->

## Going deeper: more things interviewers probe

| Topic | What to say |
|---|---|
| **Abstention design** | Threshold on reranker score; "I don't know" with a suggested contact; track the abstention rate as a metric |
| **Conflicting documents** | Prefer the newest version, or show both with dates; fix at the source by marking superseded docs |
| **Multimodal content** | Captions for images/charts via a vision model, or page-image retrieval (ColPali (ColBERT-style retrieval with PaliGemma)) |
| **PII (Personally Identifiable Information) in the corpus** | Redact at ingestion if not needed; restrict via ACL if needed; never log raw PII |
| **Evaluation drift** | Refresh the golden set quarterly from production failures |
| **Human feedback loop** | Thumbs-down → triage queue → labelled → golden set → fix |
| **Cost controls** | Per-tenant budgets, caching, model routing, max tokens, alerts on cost per query |
| **Disaster recovery** | Indexes are rebuildable from the source of truth. Document the rebuild time, snapshot regularly |
| **Agentic vs single-shot** | Default single-shot for latency; escalate to multi-step only when the router detects complex queries |
| **Graph RAG** | Consider for relationship questions ("who reports to whom", "which services depend on X") |

<p class="nav">← Previous: <a href="16-design-a-production-rag.md">16. "Design a Production RAG System": The Answer</a> &nbsp;|&nbsp; Next: <a href="18-your-pipeline-fixes.md">18. Your Pipeline: What to Fix</a> →</p>

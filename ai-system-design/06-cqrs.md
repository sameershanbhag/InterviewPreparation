# 6. CQRS (Command Query Responsibility Segregation)

<p class="crumb">AI System Design: Patterns for Production · Part 3: Staying Up Under Load · Chapter 6 of 12 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** CQRS (Command Query Responsibility Segregation).
>
> **Recap from earlier chapters:** [Bulkhead](05-bulkhead.md) (ch. 5)
>
> **Used here before its own chapter (quick explainer):**
> - **Saga**, explained fully in [ch. 7](07-saga.md): a multi-step process where each step has an undo, run in reverse if a later step fails.
> - **Idempotency**, explained fully in [ch. 7](07-saga.md): doing the same request twice has the same effect as once (e.g. no double charge on retry).
> - **RAG (Retrieval-Augmented Generation)** ([RAG book ch. 1](../rag/01-rag-in-one-page.md)): retrieval-augmented generation: fetch relevant document pieces at question time and paste them into the prompt.
> - **Chunk / chunking** ([RAG book ch. 2](../rag/02-extraction-and-chunking.md)): splitting documents into small pieces (e.g. ~500 tokens) that can be searched and pasted into a prompt.
> - **Embedding** ([RAG book ch. 3](../rag/03-embeddings-and-vector-dbs.md)): a list of numbers representing a text's meaning; similar meanings get nearby vectors ("reset password" ≈ "account recovery").
> - **BM25 (Best Matching 25)** ([RAG book ch. 8](../rag/08-bm25-keyword-search.md)): classic keyword search scoring: ranks chunks containing the query's words, weighting rare words most. Searching "error 5041" ranks chunks that literally contain "5041" first.
> - **CDC (Change Data Capture)** ([RAG book ch. 16](../rag/16-design-a-production-rag.md)): change data capture: listen to a source's change log so only edited documents get re-indexed.
<!-- /terms -->



**Concept.** Separate the **write** side (commands) from the **read** side (queries), each optimized for its job and kept in sync by events.

<!-- why -->
**Why it's called CQRS (Command Query Responsibility Segregation).** **Commands** change data (writes), **queries** read it, and the **responsibility** for each is **segregated** into different models.


![](diagrams/cqrs.png)

**Simple example.** HR edits a policy in the CMS (write model, source of truth). A change event triggers re-chunking and re-embedding into the vector and BM25 (Best Matching 25) indexes (read models). The chatbot only reads from those indexes.

**How it works**
- A RAG (Retrieval-Augmented Generation) index *is* a CQRS read model: a derived copy built for fast search.
- Re-indexing never slows query traffic; you can rebuild with a new embedding model and switch.
- Cost: **eventual consistency**. A fresh edit may be stale for seconds or minutes, so state the freshness SLA (Service Level Agreement).

> **Say it:** "The doc store is the source of truth; changes flow via CDC (Change Data Capture) into the vector and keyword indexes, which are read models I can rebuild anytime."



<!-- deep -->

## Going deeper

### Event flow in a RAG system
1. Document updated in the source (CMS, SharePoint, DB).
2. Change event via CDC (Debezium), webhook, or polling diff.
3. Queue (Kafka/SQS) → ingestion workers: parse, chunk, embed.
4. Upsert new chunks, delete old chunks for that doc_id/version.
5. Invalidate caches that used the old version.

### Failure modes
| Failure | Fix |
|---|---|
| Duplicate events, so chunks are indexed twice | Idempotent upserts keyed by (doc_id, chunk_hash) |
| Out-of-order events (v3 processed before v2) | Version numbers; ignore older versions |
| Read model drifts from source | Nightly reconciliation job compares source vs index |
| Lag grows during bulk updates | Autoscale workers; monitor queue lag as a freshness SLO (Service Level Objective) |

### Interviewer follow-ups
- **"Isn't this overkill?"** For a small static corpus, yes: a nightly rebuild is fine. It pays off when the source changes constantly, reads vastly outnumber writes, or you need to rebuild indexes without downtime.
- **"What's event sourcing and how is it different?"** Event sourcing stores every change as an event and derives state from the log; CQRS just separates read and write models. They're often combined but independent.

### Terms explained

**Read model / projection.** A copy of the data reshaped for fast reading. The vector index is a projection of your documents built for similarity search.

**Eventual consistency.** After a write, readers may briefly see old data; they'll see the new data "eventually" (seconds or minutes later).

**Idempotent upsert.** Insert-or-update keyed by a stable ID, so processing the same event twice gives the same result as once.

**Debezium.** An open-source CDC tool that reads a database's change log and publishes each row change as an event (often to Kafka).

<p class="nav">← Previous: <a href="05-bulkhead.md">5. Bulkhead Pattern</a> &nbsp;|&nbsp; Next: <a href="07-saga.md">7. Saga Pattern</a> →</p>

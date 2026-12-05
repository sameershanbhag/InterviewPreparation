# 6. CQRS (Command Query Responsibility Segregation)

<p class="crumb">AI System Design: Patterns for Production · Part 3: Staying Up Under Load · Chapter 6 of 12 · <a href="README.md">Index</a></p>

**Concept.** Separate the **write** side (commands) from the **read** side (queries), each optimized for its job and kept in sync by events.

![](diagrams/cqrs.png)

**Simple example.** HR edits a policy in the CMS (write model, source of truth). A change event triggers re-chunking and re-embedding into the vector and BM25 indexes (read models). The chatbot only reads from those indexes.

**How it works**
- A RAG index *is* a CQRS read model: a derived copy built for fast search.
- Re-indexing never slows query traffic; you can rebuild with a new embedding model and switch.
- Cost: **eventual consistency**. A fresh edit may be stale for seconds or minutes, so state the freshness SLA.

> **Say it:** "The doc store is the source of truth; changes flow via CDC into the vector and keyword indexes, which are read models I can rebuild anytime."


<p class="nav">← Previous: <a href="05-bulkhead.md">5. Bulkhead Pattern</a> &nbsp;|&nbsp; Next: <a href="07-saga.md">7. Saga Pattern</a> →</p>

# 19. PageIndex: Vectorless, Reasoning-based RAG

<p class="crumb">RAG: From Basics to Production · Part 8: Beyond Vectors · Chapter 19 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** PageIndex.
>
> **Recap from earlier chapters:** [RAG (Retrieval-Augmented Generation)](01-rag-in-one-page.md) (ch. 1) · [Agentic retrieval](01-rag-in-one-page.md) (ch. 1) · [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Embedding](03-embeddings-and-vector-dbs.md) (ch. 3) · [Hybrid search](09-hybrid-search-rrf.md) (ch. 9) · [Golden set](15-rag-evaluation.md) (ch. 15)
>
> **Used here before its own chapter (quick explainer):**
> - **QPS (Queries Per Second)** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): how many requests arrive per second. Example: 4.3M requests a day ≈ 50 QPS on average; peaks are often 2-3× that.
<!-- /terms -->



**Concept.** Instead of chunk → embed → top-k by similarity, PageIndex (by VectifyAI) builds a **table-of-contents tree** of each document and lets an **LLM (Large Language Model) reason its way down the tree** to the right pages. No vectors, no chunking. Its motto: *similarity ≠ relevance.*

![](diagrams/pageindex_tree.png)

**Simple example.** "Interest rate on the 2029 notes?" over a 240-page 10-K. Vector RAG (Retrieval-Augmented Generation) returns chunks that *sound* similar (risk factors about interest rates). PageIndex goes Financials → Item 8 → Notes: Debt (p.140-148), reads those pages and answers "4.25%, p.143", like an analyst would.

**How it works**
- **Index:** tree from the PDF layout; every node has a title, page range and LLM summary (~$0.001/page).
- **Retrieve:** the LLM reads node summaries, picks a branch, drills down, reads the full pages, and can backtrack. Answers cite pages.
- Reported: 98.7% on FinanceBench vs ~50% for vector RAG (**vendor numbers**).

| | Vector RAG | PageIndex |
|---|---|---|
| Retrieval | Similarity (fast, cheap) | LLM reasoning (seconds, costlier) |
| Explainable | Opaque scores | Traceable path + page cites |
| Best for | Many short docs, high QPS (Queries Per Second) | Long structured docs: 10-Ks, contracts, manuals |

**Limits:** several LLM calls per query; needs real document structure; navigates *within* documents, so across 100k docs you still need a first-stage search.
**Use it:** `pip install pageindex`; works with the Claude/OpenAI agent SDKs; MCP server on Cloud.

> **Say it:** "Hybrid search to pick candidate documents, then PageIndex-style tree reasoning inside long structured ones. Traceable, page-cited retrieval at higher per-query cost. I'd benchmark both on our golden set."



<!-- deep -->

## Going deeper

### Interviewer follow-ups
- **"Isn't this just agentic RAG?"** It's a structured form of it: the agent navigates a precomputed table-of-contents tree with summaries instead of issuing free-form searches. The structure makes it cheaper and more reliable than open-ended search on long documents.
- **"How does it handle a corpus of 50,000 documents?"** It doesn't navigate 50k trees. Use metadata filters or hybrid search over document-level summaries to pick a few candidate documents, then tree-navigate inside those.
- **"What's the latency?"** Several sequential LLM calls (pick branch, drill down, read pages, answer), so typically seconds. Fine for analyst workflows, too slow for high-QPS chat.
- **"How would you decide between PageIndex and vector RAG?"** Run both on the golden set for your document types. Long structured documents with cross-references favour tree navigation; many short documents favour vector/hybrid search.
- **"How does it solve the chunk boundary problem?"** It retrieves whole sections or pages by structure, not fixed-size chunks, so related content (eligibility + deadlines) stays together, and the model can read the next section if needed.

### Comparable approaches
| Approach | Structure | Retrieval |
|---|---|---|
| PageIndex | Document's own ToC tree + summaries | LLM navigates top-down |
| RAPTOR (Recursive Abstractive Processing for Tree-Organized Retrieval) | Tree built by clustering and summarising chunks | Search across tree levels by embedding |
| GraphRAG | Entity-relationship graph + community summaries | Graph traversal / global summaries |
| Long context | None | Put the whole doc in the prompt |

### Terms explained

**RAPTOR.**
*How:* (1) chunk the documents, (2) cluster similar chunks, (3) have an LLM summarise each cluster, (4) cluster and summarise those summaries, repeating up to a root. At query time, search across all levels, so broad questions match high-level summaries and specific questions match leaf chunks.
*Example:* "What are the main themes of this year's customer complaints?" matches a top-level summary, not a single ticket.

**GraphRAG.**
*How:* (1) an LLM extracts entities (people, teams, products) and relationships from every chunk, (2) builds a knowledge graph, (3) groups the graph into communities and summarises each. Queries either traverse the graph ("who owns service X and what depends on it?") or use community summaries for global questions.
*Pros:* relationship and "big picture" questions. *Cons:* expensive indexing; extraction errors propagate.

<p class="nav">← Previous: <a href="18-your-pipeline-fixes.md">18. Your Pipeline: What to Fix</a></p>

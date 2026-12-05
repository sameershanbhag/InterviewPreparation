# 17. PageIndex: Vectorless, Reasoning-based RAG

<p class="crumb">RAG: From Basics to Production · Part 7: Beyond Vectors · Chapter 17 of 17 · <a href="README.md">Index</a></p>

**Concept.** Instead of chunk → embed → top-k by similarity, PageIndex (by VectifyAI) builds a **table-of-contents tree** of each document and lets an **LLM reason its way down the tree** to the right pages. No vectors, no chunking. Its motto: *similarity ≠ relevance.*

![](diagrams/pageindex_tree.png)

**Simple example.** "Interest rate on the 2029 notes?" over a 240-page 10-K. Vector RAG returns chunks that *sound* similar (risk factors about interest rates). PageIndex goes Financials → Item 8 → Notes: Debt (p.140-148), reads those pages and answers "4.25%, p.143", like an analyst would.

**How it works**
- **Index:** tree from the PDF layout; every node has a title, page range and LLM summary (~$0.001/page).
- **Retrieve:** the LLM reads node summaries, picks a branch, drills down, reads the full pages, and can backtrack. Answers cite pages.
- Reported: 98.7% on FinanceBench vs ~50% for vector RAG (**vendor numbers**).

| | Vector RAG | PageIndex |
|---|---|---|
| Retrieval | Similarity (fast, cheap) | LLM reasoning (seconds, costlier) |
| Explainable | Opaque scores | Traceable path + page cites |
| Best for | Many short docs, high QPS | Long structured docs: 10-Ks, contracts, manuals |

**Limits:** several LLM calls per query; needs real document structure; navigates *within* documents, so across 100k docs you still need a first-stage search.
**Use it:** `pip install pageindex`; works with the Claude/OpenAI agent SDKs; MCP server on Cloud.

> **Say it:** "Hybrid search to pick candidate documents, then PageIndex-style tree reasoning inside long structured ones. Traceable, page-cited retrieval at higher per-query cost. I'd benchmark both on our golden set."


<p class="nav">← Previous: <a href="16-your-pipeline-fixes.md">16. Your Pipeline: What to Fix</a></p>

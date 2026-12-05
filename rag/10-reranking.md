# 10. Reranking

<p class="crumb">RAG: From Basics to Production · Part 3: Making Retrieval Smarter · Chapter 10 of 17 · <a href="README.md">Index</a></p>

**Concept.** After fusion, a **cross-encoder** reads (original question, chunk) *together* and re-scores. Retrieve ~50, rerank, keep the top ~5.

**Where it sits:** rewrites → hybrid retrieve each → RRF → **rerank against the ORIGINAL question** → top 5 → LLM.

**Why fusion isn't enough (the key insight)**
- Fusion is a **popularity vote**; nobody read the chunk next to the question.
- Your rewrites are variations on one theme, so they make **correlated errors**. A right-topic, wrong-specifics chunk shows up in all of them and gets promoted.
- Multi-query improves **recall** (right chunk in the pool). Reranking improves **precision** (right chunk at the top).

**Simple test.** Take 10 known questions. If the right chunk is usually in your top 5 but at #4-5, a reranker fixes it.

**Options:** Cohere Rerank (API), BGE-reranker / Jina / mxbai (self-hosted).

> **Say it:** "Fusion widens recall; a cross-encoder reranker against the original question fixes precision. It's usually the highest-ROI addition."


<p class="nav">← Previous: <a href="09-bi-encoder-vs-cross-encoder.md">9. Bi-encoder vs Cross-encoder (the Retrieval Accuracy Gap)</a> &nbsp;|&nbsp; Next: <a href="11-colbert-late-interaction.md">11. ColBERT: Late Interaction</a> →</p>

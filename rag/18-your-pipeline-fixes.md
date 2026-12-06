# 18. Your Pipeline: What to Fix

<p class="crumb">RAG: From Basics to Production · Part 7: Production and the Interview · Chapter 18 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **Recap from earlier chapters:** [RAG (Retrieval-Augmented Generation)](01-rag-in-one-page.md) (ch. 1) · [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Vector database](03-embeddings-and-vector-dbs.md) (ch. 3) · [BM25 (Best Matching 25)](08-bm25-keyword-search.md) (ch. 8) · [Hybrid search](09-hybrid-search-rrf.md) (ch. 9) · [RRF (Reciprocal Rank Fusion)](09-hybrid-search-rrf.md) (ch. 9) · [Query rewriting](10-query-techniques.md) (ch. 10) · [Multi-query / RAG fusion](10-query-techniques.md) (ch. 10) · [Cross-encoder](11-bi-encoder-vs-cross-encoder.md) (ch. 11) · [Reranking](12-reranking.md) (ch. 12) · [Recall@k](15-rag-evaluation.md) (ch. 15) · [MRR (Mean Reciprocal Rank)](15-rag-evaluation.md) (ch. 15) · [Golden set](15-rag-evaluation.md) (ch. 15)
>
> **Used here before its own chapter (quick explainer):**
> - **PageIndex**, explained fully in [ch. 19](19-pageindex-vectorless-rag.md): retrieval without vectors: an LLM navigates a document's table-of-contents tree to the right pages.
<!-- /terms -->



**What you have (Milvus):** the LLM (Large Language Model) rewrites each question into 2-3 standalone versions → search each → your own RRF (Reciprocal Rank Fusion) → send to the LLM.

![](diagrams/sameer_pipeline.png)

| Item | Verdict |
|---|---|
| Multi-query + your own RRF | **Correct.** It's "RAG (Retrieval-Augmented Generation) fusion". Milvus's built-in fusion merges *fields* (dense vs sparse) for one query; you merge *queries*. Both are valid. |
| Fusing on scores | **Fix:** use **ranks**, not raw scores. |
| Dense-only per rewrite? | **Check:** one vector field = dense only; a second sparse field = hybrid. Run hybrid per rewrite, then fuse all ~6 lists. |
| No reranker | **Biggest gap:** fuse to 30-50, cross-encoder rerank vs the original question, keep the top 5. |



<!-- deep -->

## Going deeper: a concrete upgrade plan

1. **Measure first:** build a 50-100 question golden set with the correct chunk IDs. Record Recall@5, Recall@20 and MRR (Mean Reciprocal Rank) today.
2. **Fix fusion:** switch RRF to ranks (k = 60). Re-measure.
3. **Turn on hybrid:** add a sparse (BM25 (Best Matching 25)) field in Milvus and run dense + sparse per rewrite. Expect gains on IDs and codes.
4. **Add a reranker:** fuse to 30-50 → BGE-reranker or Cohere Rerank → top 5. Expect MRR to jump.
5. **Fix boundary misses:** heading-path headers on each chunk, plus neighbour or parent expansion for the final top 5.
6. **Add abstention:** if the top reranker score is below a threshold, say you don't know.
7. **Log everything:** rewrites, retrieved IDs and scores per stage, so you can see where each failure happens.

**Milvus specifics:** hybrid search via `hybrid_search()` with a dense `AnnSearchRequest` and a sparse `AnnSearchRequest`, plus an `RRFRanker(k=60)` or `WeightedRanker`. Milvus 2.5+ can generate BM25 sparse vectors from raw text with a built-in function, so you don't have to compute them yourself.

<p class="nav">← Previous: <a href="17-what-most-candidates-miss.md">17. What Most Candidates Miss (gaps from your chat)</a> &nbsp;|&nbsp; Next: <a href="19-pageindex-vectorless-rag.md">19. PageIndex: Vectorless, Reasoning-based RAG</a> →</p>

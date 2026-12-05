# 16. Your Pipeline: What to Fix

<p class="crumb">RAG: From Basics to Production · Part 6: Production and the Interview · Chapter 16 of 17 · <a href="README.md">Index</a></p>

**What you have (Milvus):** the LLM rewrites each question into 2-3 standalone versions → search each → your own RRF → send to the LLM.

![](diagrams/sameer_pipeline.png)

| Item | Verdict |
|---|---|
| Multi-query + your own RRF | **Correct.** It's "RAG fusion". Milvus's built-in fusion merges *fields* (dense vs sparse) for one query; you merge *queries*. Both are valid. |
| Fusing on scores | **Fix:** use **ranks**, not raw scores. |
| Dense-only per rewrite? | **Check:** one vector field = dense only; a second sparse field = hybrid. Run hybrid per rewrite, then fuse all ~6 lists. |
| No reranker | **Biggest gap:** fuse to 30-50, cross-encoder rerank vs the original question, keep the top 5. |


<p class="nav">← Previous: <a href="15-what-most-candidates-miss.md">15. What Most Candidates Miss (gaps from your chat)</a> &nbsp;|&nbsp; Next: <a href="17-pageindex-vectorless-rag.md">17. PageIndex: Vectorless, Reasoning-based RAG</a> →</p>

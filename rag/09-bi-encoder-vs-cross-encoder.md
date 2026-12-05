# 9. Bi-encoder vs Cross-encoder (the Retrieval Accuracy Gap)

<p class="crumb">RAG: From Basics to Production · Part 3: Making Retrieval Smarter · Chapter 9 of 17 · <a href="README.md">Index</a></p>

**Concept.** Vector search uses a **bi-encoder**: query and document become vectors *separately*, so they never "see" each other. Results feel close but not right. A **cross-encoder** reads query and document *together* and judges real relevance, but is too slow to run on everything.

![](diagrams/bi_vs_cross.png)

**Simple example.** Query: *"Refund **after** 30 days?"* The bi-encoder's top hit is *"Refunds available **within** 30 days"* (similar words, opposite meaning). The cross-encoder spots "after" vs "within" and picks *"After 30 days, store credit only."*

**How it works**
- Bi-encoder: fast (milliseconds over millions), good at topic, misses negation and specifics.
- Cross-encoder: about 10-50 ms *per pair*, understands the relationship.
- Use both as a funnel: retrieve the top 50-100 with a bi-encoder (recall), rerank them with a cross-encoder (precision), send the top 5 to the LLM.

![](diagrams/retrieve_rerank.png)

> **Say it:** "Embeddings are computed in isolation, so I retrieve wide with bi-encoder plus BM25 for recall, then rerank the top 50 with a cross-encoder for precision."


<p class="nav">← Previous: <a href="08-query-techniques.md">8. Query-side Techniques</a> &nbsp;|&nbsp; Next: <a href="10-reranking.md">10. Reranking</a> →</p>

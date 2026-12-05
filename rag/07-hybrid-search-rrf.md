# 7. Hybrid Search + Reciprocal Rank Fusion

<p class="crumb">RAG: From Basics to Production · Part 2: Finding the Right Chunks · Chapter 7 of 17 · <a href="README.md">Index</a></p>

**Concept.** Run **BM25 and vector search separately**, then **merge the two ranked lists**. They don't blend inside one index.

![](diagrams/hybrid_rrf.png)

**Simple example.** "Why does error 5041 appear on login?" BM25 ranks chunk42 (contains "5041") first. Vector search ranks chunk19 (about auth failures) first and chunk42 second. Merged, chunk42 wins because both liked it.

**How it works**
- BM25 scores (like 18.3) and cosine scores (0-1) aren't comparable, so **throw scores away and use positions**.
- RRF: `score = Σ 1/(k + rank)` across lists (k ≈ 60).
- Anything both liked rises; anything one found still gets a shot.
- Built into Weaviate, Qdrant and Milvus (dense + sparse fields); Pinecone uses sparse-dense vectors.

> **Say it:** "I run dense and BM25 in parallel and fuse by rank with RRF, because raw scores aren't comparable."


<p class="nav">← Previous: <a href="06-bm25-keyword-search.md">6. BM25 and the Inverted Index</a> &nbsp;|&nbsp; Next: <a href="08-query-techniques.md">8. Query-side Techniques</a> →</p>

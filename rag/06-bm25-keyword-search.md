# 6. BM25 and the Inverted Index

<p class="crumb">RAG: From Basics to Production · Part 2: Finding the Right Chunks · Chapter 6 of 17 · <a href="README.md">Index</a></p>

**Concept.** BM25 is a **scoring formula** for keyword matching. The **inverted index** is the structure it runs on: like a textbook's back index, word → list of chunks.

**Simple example.** Search "error 5041". The index instantly returns the 7 chunks containing "5041", and BM25 orders them.

**BM25 asks three questions**
1. **How often** does the word appear in this chunk? (more is better, with diminishing returns)
2. **How rare** is the word overall? "password" is everywhere and counts little; "5041" is rare and counts a lot.
3. **How long** is the chunk? Two mentions in a short page beat two in a 100-page manual.

**Strength:** exact tokens (codes, names, IDs). **Weakness:** no idea that "password" ≈ "credentials".
HNSW is only for vectors; keyword search uses its own inverted index. In Postgres that's full-text search with a GIN index.

> **Say it:** "BM25 scores term frequency, rarity and length over an inverted index. It catches exact identifiers that embeddings miss."


<p class="nav">← Previous: <a href="05-hnsw-graph-index.md">5. HNSW: Graph Index ("Flight → Train → Taxi")</a> &nbsp;|&nbsp; Next: <a href="07-hybrid-search-rrf.md">7. Hybrid Search + Reciprocal Rank Fusion</a> →</p>

# 5. HNSW: Graph Index ("Flight → Train → Taxi")

<p class="crumb">RAG: From Basics to Production · Part 2: Finding the Right Chunks · Chapter 5 of 17 · <a href="README.md">Index</a></p>

**Concept.** Every chunk is a node linked to its nearest neighbours. Search = **greedy walk**: step to whichever neighbour is closer to the query, and stop when none is. Higher layers are sparse with long links, so you take big strides first.

![](diagrams/hnsw.png)

**Simple example.** Travelling to a house: a flight to the right city, a train to the town, a taxi to the door. That's about **10-20 hops** total, not thousands.

**Things that confused you in the chat (now clear)**
- **Connected ≠ similar.** Every node is *always* wired to its nearest available neighbours, even faint ones. Long links are fire exits between topics; the search never treats them as answers.
- **The entry point is fixed** (same top-layer node for every query). Randomness is only used at build time, so search is deterministic.

**Knobs:** `M` (links per node: recall vs RAM), `ef_search` (query-time width: speed vs recall). It lives in RAM and is the default in Pinecone, Weaviate, Qdrant, Milvus and pgvector.

> **Say it:** "HNSW is a layered proximity graph; search greedily descends from sparse long-range layers to dense local ones. ef_search is the recall/latency dial."


<p class="nav">← Previous: <a href="04-ivf-clustering.md">4. IVF: Clustering Index ("the Supermarket")</a> &nbsp;|&nbsp; Next: <a href="06-bm25-keyword-search.md">6. BM25 and the Inverted Index</a> →</p>

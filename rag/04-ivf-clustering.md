# 4. IVF: Clustering Index ("the Supermarket")

<p class="crumb">RAG: From Basics to Production · Part 2: Finding the Right Chunks · Chapter 4 of 17 · <a href="README.md">Index</a></p>

**Concept.** Group all vectors into clusters, each with a **centroid** (the "aisle sign"). At query time, compare with the centroids only, open the closest few clusters, and search inside them.

![](diagrams/ivf.png)

**Simple example.** You want oat milk. You read the aisle signs, go to Dairy and search only there. That's 1,000 centroid comparisons + ~50k vectors instead of 50M.

**How it works**
- **Failure mode:** oat milk stocked in the cereal aisle. A chunk near a cluster boundary can sit in an aisle you didn't open.
- **The dial:** `nprobe` = how many aisles to open. More = slower but better recall.
- Lower memory than HNSW (especially with PQ compression). Good for huge, memory-constrained corpora.

> **Say it:** "IVF clusters vectors and searches only the nearest clusters; nprobe trades speed for recall."


<p class="nav">← Previous: <a href="03-embeddings-and-vector-dbs.md">3. Embeddings and Vector Databases</a> &nbsp;|&nbsp; Next: <a href="05-hnsw-graph-index.md">5. HNSW: Graph Index ("Flight → Train → Taxi")</a> →</p>

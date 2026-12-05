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



<!-- deep -->

## Going deeper

### Numbers and defaults
- **nlist** (number of clusters): roughly √N to 4√N. 1M vectors → about 1,000-4,000 clusters.
- **nprobe**: start at 1-5% of nlist (e.g. 16-64), raise until recall@10 hits target (often 0.95).
- **IVF-PQ** (product quantization): splits each vector into sub-vectors and stores a short code for each. 1,024-dim float vector (4 KB) → ~64 bytes. Massive memory savings, some accuracy loss; rescore top candidates with full vectors.

### Failure modes
| Failure | Cause | Fix |
|---|---|---|
| Recall drops over time | Data drifted since clusters were trained (new topics) | Retrain centroids periodically |
| Some queries slow | Unbalanced clusters (one huge cluster) | More clusters, rebalance |
| Boundary misses | Answer in an unopened neighbouring cluster | Raise nprobe |
| Needs training data | IVF must run k-means first | Train on a representative sample before bulk insert |

### IVF vs HNSW: when to pick which
- **HNSW:** default for most apps; great recall/latency; easy incremental inserts; memory hungry.
- **IVF(-PQ):** billions of vectors, tight memory, GPU search (FAISS GPU), batch workloads.
- **DiskANN:** graph index that lives mostly on SSD; huge corpora at lower RAM cost.

### Interviewer follow-ups
- **"How do you measure ANN quality?"** Recall@k against brute-force results on a sample of queries, plus p95/p99 latency. Tune nprobe/ef_search to hit both.
- **"Your index is 2 TB of vectors. What now?"** Quantize (PQ or int8/binary with rescoring), shard across nodes, consider DiskANN, or cut dimensions with Matryoshka embeddings.

<p class="nav">← Previous: <a href="03-embeddings-and-vector-dbs.md">3. Embeddings and Vector Databases</a> &nbsp;|&nbsp; Next: <a href="05-hnsw-graph-index.md">5. HNSW: Graph Index ("Flight → Train → Taxi")</a> →</p>

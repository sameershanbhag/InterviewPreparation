# 6. IVF: Clustering Index ("the Supermarket")

<p class="crumb">RAG: From Basics to Production · Part 3: Finding the Right Chunks · Chapter 6 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** IVF (Inverted File index).
>
> **Recap from earlier chapters:** [RAG (Retrieval-Augmented Generation)](01-rag-in-one-page.md) (ch. 1) · [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Embedding](03-embeddings-and-vector-dbs.md) (ch. 3) · [ANN (Approximate Nearest Neighbour)](03-embeddings-and-vector-dbs.md) (ch. 3) · [Quantization](03-embeddings-and-vector-dbs.md) (ch. 3)
>
> **Used here before its own chapter (quick explainer):**
> - **HNSW (Hierarchical Navigable Small World)**, explained fully in [ch. 7](07-hnsw-graph-index.md): a layered graph index that walks from far-reaching links to local ones to find nearest vectors fast ("flight, train, taxi").
> - **Inverted index**, explained fully in [ch. 8](08-bm25-keyword-search.md): a word → list-of-chunks lookup table (like a textbook's back index) that keyword search runs on.
> - **Recall@k**, explained fully in [ch. 15](15-rag-evaluation.md): out of all test questions, the share where at least one correct chunk appears in the top k results ("@k" = "looking at the top k"). Example: 100 questions, the right chunk is in the top 5 for 82 of them → Recall@5 = 0.82. It matters because the LLM can only use what you retrieve. Also called hit rate@k.
> - **Latency percentiles (p50 / p95 / p99)** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): p95 = 95% of requests are faster than this value. Example: 100 requests; sort their times; the 95th one took 2.8 s → p95 = 2.8 s. Averages hide slow outliers, percentiles show what unlucky users feel.
<!-- /terms -->



**Concept.** Group all vectors into clusters, each with a **centroid** (the "aisle sign"). At query time, compare with the centroids only, open the closest few clusters, and search inside them.

<!-- why -->
**Why it's called IVF (Inverted File).** Borrowed from keyword search's *inverted index* (word → list of documents). Here it's cluster → list of vectors in that cluster. You "invert" the lookup: instead of scanning every vector, you go from the cluster to its list.


![](diagrams/ivf.png)

**Simple example.** You want oat milk. You read the aisle signs, go to Dairy and search only there. That's 1,000 centroid comparisons + ~50k vectors instead of 50M.

**How it works**
- **Failure mode:** oat milk stocked in the cereal aisle. A chunk near a cluster boundary can sit in an aisle you didn't open.
- **The dial:** `nprobe` = how many aisles to open. More = slower but better recall.
- Lower memory than HNSW (Hierarchical Navigable Small World) (especially with PQ (Product Quantization) compression). Good for huge, memory-constrained corpora.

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
- **IVF(-PQ):** billions of vectors, tight memory, GPU search (FAISS (Facebook AI Similarity Search) GPU), batch workloads.
- **DiskANN:** graph index that lives mostly on SSD; huge corpora at lower RAM cost.

### Interviewer follow-ups
- **"How do you measure ANN (Approximate Nearest Neighbour) quality?"** Recall@k against brute-force results on a sample of queries, plus p95/p99 latency. Tune nprobe/ef_search to hit both.
- **"Your index is 2 TB of vectors. What now?"** Quantize (PQ or int8/binary with rescoring), shard across nodes, consider DiskANN, or cut dimensions with Matryoshka embeddings.

### Terms explained

**k-means clustering (how IVF builds its aisles).**
1. Pick nlist random vectors as starting centroids.
2. Assign every vector to its nearest centroid.
3. Move each centroid to the average of its assigned vectors.
4. Repeat 2-3 until centroids stop moving.

**Product quantization (PQ).**
*How:* split each 1,024-dim vector into, say, 64 sub-vectors of 16 dims. For each sub-vector position, learn 256 typical patterns (a codebook). Store each sub-vector as the ID (0-255) of its closest pattern. The vector becomes 64 bytes instead of 4,096.
*Example:* like describing a face as "eyes type 17, nose type 203, mouth type 88" instead of storing the photo.
*Pros:* 50-100× less memory. *Cons:* approximate distances; rescore the top candidates with full vectors.

**DiskANN.** A graph index (like HNSW) designed so most data lives on SSD, with only a compressed copy in RAM. Lets one machine search billions of vectors at much lower RAM cost, with slightly higher latency.

<p class="nav">← Previous: <a href="05-charts-images-slides-scans.md">5. Charts, Images, Slides and Scans (Multimodal RAG)</a> &nbsp;|&nbsp; Next: <a href="07-hnsw-graph-index.md">7. HNSW: Graph Index ("Flight → Train → Taxi")</a> →</p>

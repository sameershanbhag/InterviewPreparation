# 7. HNSW: Graph Index ("Flight → Train → Taxi")

<p class="crumb">RAG: From Basics to Production · Part 3: Finding the Right Chunks · Chapter 7 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** HNSW (Hierarchical Navigable Small World).
>
> **Recap from earlier chapters:** [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Vector database](03-embeddings-and-vector-dbs.md) (ch. 3) · [ANN (Approximate Nearest Neighbour)](03-embeddings-and-vector-dbs.md) (ch. 3) · [Quantization](03-embeddings-and-vector-dbs.md) (ch. 3) · [IVF (Inverted File index)](06-ivf-clustering.md) (ch. 6)
>
> **Used here before its own chapter (quick explainer):**
> - **BM25 (Best Matching 25)**, explained fully in [ch. 8](08-bm25-keyword-search.md): classic keyword search scoring: ranks chunks containing the query's words, weighting rare words most. Searching "error 5041" ranks chunks that literally contain "5041" first.
> - **Inverted index**, explained fully in [ch. 8](08-bm25-keyword-search.md): a word → list-of-chunks lookup table (like a textbook's back index) that keyword search runs on.
> - **Recall@k**, explained fully in [ch. 15](15-rag-evaluation.md): out of all test questions, the share where at least one correct chunk appears in the top k results ("@k" = "looking at the top k"). Example: 100 questions, the right chunk is in the top 5 for 82 of them → Recall@5 = 0.82. It matters because the LLM can only use what you retrieve. Also called hit rate@k.
> - **Latency percentiles (p50 / p95 / p99)** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): p95 = 95% of requests are faster than this value. Example: 100 requests; sort their times; the 95th one took 2.8 s → p95 = 2.8 s. Averages hide slow outliers, percentiles show what unlucky users feel.
<!-- /terms -->



**Concept.** Every chunk is a node linked to its nearest neighbours. Search = **greedy walk**: step to whichever neighbour is closer to the query, and stop when none is. Higher layers are sparse with long links, so you take big strides first.

<!-- why -->
**Why it's called HNSW (Hierarchical Navigable Small World).** **Small world** comes from the "six degrees of separation" idea: in a small-world network, any two nodes are connected by a short chain of hops because most links are local but a few are long-range shortcuts. **Navigable** means you can find that short path greedily, using only local information ("which neighbour is closer to the target?"). **Hierarchical** means those long-range shortcuts are organised into layers (sparse top layers with long links, dense bottom layer with short links), so search starts with big jumps and refines downward.


![](diagrams/hnsw.png)

**Simple example.** Travelling to a house: a flight to the right city, a train to the town, a taxi to the door. That's about **10-20 hops** total, not thousands.

**Things that confused you in the chat (now clear)**
- **Connected ≠ similar.** Every node is *always* wired to its nearest available neighbours, even faint ones. Long links are fire exits between topics; the search never treats them as answers.
- **The entry point is fixed** (same top-layer node for every query). Randomness is only used at build time, so search is deterministic.

**Knobs:** `M` (links per node: recall vs RAM), `ef_search` (query-time width: speed vs recall). It lives in RAM and is the default in Pinecone, Weaviate, Qdrant, Milvus and pgvector.

> **Say it:** "HNSW is a layered proximity graph; search greedily descends from sparse long-range layers to dense local ones. ef_search is the recall/latency dial."



<!-- deep -->

## Going deeper

### Numbers and defaults
| Param | Meaning | Typical |
|---|---|---|
| `M` | Links per node | 16-32 (higher = better recall, more RAM) |
| `ef_construction` | Search width while building | 100-400 (higher = better graph, slower build) |
| `ef_search` | Search width at query time | 50-200; must be ≥ k |
| Memory | Vectors + ~`M × 2 × 4` bytes of links per node | Graph adds ~10-30% over raw vectors at M=16 |
| Latency | Millions of vectors | ~1-10 ms per query in RAM |

### Failure modes and fixes
| Failure | Cause | Fix |
|---|---|---|
| Filtered queries return too few results | Filter applied after graph walk | Filtered HNSW / pre-filtering; partition by tenant |
| Recall degrades after many deletes | Tombstoned nodes break paths | Periodic rebuild / compaction |
| Out of memory | Graph must stay in RAM | Quantize vectors, shard, or DiskANN |
| Slow bulk build | Inserting tens of millions of nodes one by one | Parallel build, build offline then swap |
| Nondeterminism across rebuilds | Random layer assignment at build | Pin seed if you need reproducibility across builds |

### Interviewer follow-ups
- **"Why is HNSW search fast?"** Upper layers are sparse with long links, so a few hops reach the right region; lower layers refine. Total hops grow roughly logarithmically with N.
- **"How do you tune it?"** Fix M (16) and ef_construction (200), then sweep ef_search and plot recall@10 vs p95 latency; pick the knee.
- **"How do you handle multi-tenant search?"** Separate indexes or partitions per large tenant; payload-indexed filtering for small tenants; never rely on post-filtering for security.

### Terms explained

**Greedy search.** At each step, move to whichever neighbour is closest to the target; stop when no neighbour is closer. "Greedy" because it never steps backwards.

**ef_search (the beam).** Instead of tracking just one current best node, the search keeps a list of the ef best candidates found so far and explores from all of them. ef = 10 is fast but can get stuck in a local dead end; ef = 200 explores more and finds the true nearest more often.

**Filtered HNSW.** The graph walk skips (or deprioritises) nodes that fail the filter while still using them as stepping stones, so you get k valid results without post-filtering. Qdrant, Weaviate, Milvus and pgvector (iterative scan) support variants of this.

**Recall@10 (for ANN (Approximate Nearest Neighbour)).** Of the true 10 nearest neighbours (found by brute force), how many did the index return? 9 of 10 = 0.9.

<p class="nav">← Previous: <a href="06-ivf-clustering.md">6. IVF: Clustering Index ("the Supermarket")</a> &nbsp;|&nbsp; Next: <a href="08-bm25-keyword-search.md">8. BM25 and the Inverted Index</a> →</p>

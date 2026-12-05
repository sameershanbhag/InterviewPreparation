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



<!-- deep -->

## Going deeper

### Worked RRF example (k = 60)
| Chunk | BM25 rank | Vector rank | RRF score |
|---|---|---|---|
| chunk42 | 1 | 2 | 1/61 + 1/62 = **0.0325** |
| chunk19 | 3 | 1 | 1/63 + 1/61 = **0.0323** |
| chunk7 | 2 | (not found) | 1/62 = 0.0161 |
| chunk88 | (not found) | 3 | 1/63 = 0.0159 |

k = 60 smooths things so the gap between rank 1 and rank 2 isn't huge; agreement across lists matters more than a single #1.

### RRF vs weighted score fusion
| | RRF | Weighted (α·dense + (1−α)·sparse) |
|---|---|---|
| Needs score normalisation | No | Yes (min-max or z-score per query) |
| Tuning | Almost none | α must be tuned per corpus |
| Uses score gaps | No (ranks only) | Yes |
| Default choice | ✅ | When you have eval data to tune α |

### Failure modes and fixes
| Failure | Fix |
|---|---|
| One side returns junk that still gets RRF points | Take top 20-50 from each side, then **rerank** the fused list |
| Exact-ID queries diluted by vector results | Query router: if the query looks like an ID or code, weight BM25 higher |
| Different filters on each side | Apply identical metadata/ACL filters to both searches |
| Latency doubles | Run both searches in parallel; they're independent |

### Numbers
- Retrieve 20-50 per side, fuse, rerank down to 5-8.
- Hybrid typically adds a few ms if run in parallel.

### Interviewer follow-ups
- **"Why not just normalise and add the scores?"** BM25 scores have no fixed scale and vary per query; cosine scores cluster in a narrow band. Normalising is fragile; RRF sidesteps it.
- **"Does hybrid ever hurt?"** On purely conversational, paraphrased queries, BM25 adds noise, but a reranker after fusion removes most of it. Measure on your golden set.

<p class="nav">← Previous: <a href="06-bm25-keyword-search.md">6. BM25 and the Inverted Index</a> &nbsp;|&nbsp; Next: <a href="08-query-techniques.md">8. Query-side Techniques</a> →</p>

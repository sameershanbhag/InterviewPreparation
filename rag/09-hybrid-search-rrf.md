# 9. Hybrid Search + Reciprocal Rank Fusion

<p class="crumb">RAG: From Basics to Production · Part 3: Finding the Right Chunks · Chapter 9 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Hybrid search, RRF (Reciprocal Rank Fusion).
>
> **Recap from earlier chapters:** [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Embedding](03-embeddings-and-vector-dbs.md) (ch. 3) · [Vector database](03-embeddings-and-vector-dbs.md) (ch. 3) · [Cosine similarity](03-embeddings-and-vector-dbs.md) (ch. 3) · [BM25 (Best Matching 25)](08-bm25-keyword-search.md) (ch. 8) · [Inverted index](08-bm25-keyword-search.md) (ch. 8)
>
> **Used here before its own chapter (quick explainer):**
> - **Reranking**, explained fully in [ch. 12](12-reranking.md): a second pass that re-scores the top ~50 results with a cross-encoder and keeps the best ~5.
> - **Golden set**, explained fully in [ch. 15](15-rag-evaluation.md): a fixed set of test questions with known correct sources/answers, used to score every change.
> - **ACL (Access Control List) filtering**, explained fully in [ch. 16](16-design-a-production-rag.md): access-control lists on each chunk, used as a search filter so users only retrieve what they may see.
<!-- /terms -->



**Concept.** Run **BM25 (Best Matching 25) and vector search separately**, then **merge the two ranked lists**. They don't blend inside one index.

<!-- why -->
**Why it's called RRF (Reciprocal Rank Fusion).** Each result scores the **reciprocal** (1 / x) of its **rank**, and the lists are **fused** by adding those scores.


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

### Terms explained

**Min-max normalisation (for weighted fusion).** Rescale each list's scores to 0-1 per query: `(score − min) / (max − min)`. Then `final = α × dense + (1 − α) × sparse`, e.g. α = 0.6.
*Example:* BM25 scores [18.3, 12.1, 4.0] → [1.0, 0.57, 0]. Cosine [0.82, 0.80, 0.71] → [1.0, 0.82, 0].
*Weakness:* the top result always becomes 1.0, even if it's bad; one outlier squashes everything else.

**Sparse vs dense vectors.** Dense: every one of ~1,024 numbers is filled (embeddings). Sparse: tens of thousands of dimensions (one per vocabulary word) but almost all zero (BM25, SPLADE (SParse Lexical AnD Expansion model)). Vector DBs store sparse vectors as (index, value) pairs.

**Query router for hybrid weight.** A simple rule or classifier inspects the query: if it contains IDs, codes or quoted phrases, give BM25 more weight; if it's a natural-language question, give dense more weight.

<p class="nav">← Previous: <a href="08-bm25-keyword-search.md">8. BM25 and the Inverted Index</a> &nbsp;|&nbsp; Next: <a href="10-query-techniques.md">10. Query-side Techniques</a> →</p>

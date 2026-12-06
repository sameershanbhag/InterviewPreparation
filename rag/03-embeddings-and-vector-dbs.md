# 3. Embeddings and Vector Databases

<p class="crumb">RAG: From Basics to Production · Part 1: Foundations · Chapter 3 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Embedding, Vector database, Cosine similarity, ANN (Approximate Nearest Neighbour), Quantization.
>
> **Recap from earlier chapters:** [RAG (Retrieval-Augmented Generation)](01-rag-in-one-page.md) (ch. 1) · [Fine-tuning](01-rag-in-one-page.md) (ch. 1) · [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2)
>
> **Used here before its own chapter (quick explainer):**
> - **IVF (Inverted File index)**, explained fully in [ch. 6](06-ivf-clustering.md): an index that groups vectors into clusters and only searches the closest few clusters ("read the aisle signs").
> - **HNSW (Hierarchical Navigable Small World)**, explained fully in [ch. 7](07-hnsw-graph-index.md): a layered graph index that walks from far-reaching links to local ones to find nearest vectors fast ("flight, train, taxi").
> - **BM25 (Best Matching 25)**, explained fully in [ch. 8](08-bm25-keyword-search.md): classic keyword search scoring: ranks chunks containing the query's words, weighting rare words most. Searching "error 5041" ranks chunks that literally contain "5041" first.
> - **Hybrid search**, explained fully in [ch. 9](09-hybrid-search-rrf.md): run keyword (BM25) and vector search side by side and merge the results.
> - **HyDE (Hypothetical Document Embeddings)**, explained fully in [ch. 10](10-query-techniques.md): have an LLM write a fake answer and search with that, since it looks more like a real document.
> - **Cross-encoder**, explained fully in [ch. 11](11-bi-encoder-vs-cross-encoder.md): reads the query and a document together and scores relevance (slow, precise).
> - **Reranking**, explained fully in [ch. 12](12-reranking.md): a second pass that re-scores the top ~50 results with a cross-encoder and keeps the best ~5.
> - **Golden set**, explained fully in [ch. 15](15-rag-evaluation.md): a fixed set of test questions with known correct sources/answers, used to score every change.
<!-- /terms -->



**Concept.** An embedding model turns text into a vector so that **similar meaning ends up nearby**.

<!-- why -->
**ANN = Approximate Nearest Neighbour:** "nearest neighbour" is the closest vector to the query; "approximate" means we accept almost-always-correct results in exchange for speed.


**Simple example.** "How do I reset my password?" and "Account recovery steps" share no words but sit close together. "Office parking rules" is far away.

**How it works**
- Nearness is a computed number (cosine similarity), in 768-3,072 dimensions instead of 2.
- Hosted (OpenAI, Cohere, Voyage) for quality without ops; self-host (BGE (BAAI General Embedding), E5 (EmbEddings from bidirEctional Encoder rEpresentations)) when data can't leave your network or volume is huge.
- Same model for queries and docs. Changing models means re-embedding everything, so version the index.
- **Weakness:** exact tokens (error codes, part numbers). That's why we pair embeddings with **BM25** (Best Matching 25), classic keyword search that ranks chunks literally containing the query's rarest words (full explanation in [chapter 8](08-bm25-keyword-search.md)).

**Vector DBs:** Pinecone, Weaviate, Qdrant, Milvus; pgvector if you're on Postgres; FAISS (Facebook AI Similarity Search) flat for small corpora.
**Brute force** (compare against everything) is exact, and fine up to ~100k chunks. Beyond that, use **approximate nearest neighbour (ANN)**: IVF (Inverted File index) or HNSW (Hierarchical Navigable Small World).

> **Say it:** "Embeddings capture meaning but miss exact strings, so I pair them with BM25. Under ~100k chunks a flat index is fine; beyond that, HNSW."



<!-- deep -->

## Going deeper

### How embedding models are trained (one paragraph you can say)
Contrastive learning: the model sees pairs that should match (question, its answer passage) and pushes their vectors together while pushing unrelated passages apart. That's why embeddings capture "aboutness" well but are fuzzy on exact tokens, negation and numbers.

### Failure modes and fixes

| Failure | Example | Fix |
|---|---|---|
| Exact identifiers missed | "SKU-88213", "error 5041" | Hybrid with BM25 |
| Negation ignored | "not eligible" ≈ "eligible" | Reranker (cross-encoder) |
| Numbers/dates fuzzy | "2023 report" retrieves 2024 | Metadata filters on year |
| Domain jargon | Medical/legal terms embedded poorly | Domain embedding model, or fine-tune embeddings on your (query, passage) pairs |
| Query/doc asymmetry | Short question vs long passage | Models with query/document prefixes (E5: "query:" / "passage:"); HyDE (Hypothetical Document Embeddings) |
| Multilingual corpus | Spanish question, English doc | Multilingual embedding model |
| Model upgrade mixes vectors | Half the index on v1, half on v2: garbage similarity | Never mix; rebuild a new index and switch over |

### Numbers and defaults

| Thing | Value |
|---|---|
| Dimensions | 384 (small) / 768 / 1,024 / 1,536-3,072 (large) |
| Memory per vector | dims × 4 bytes (float32): 1,024 dims ≈ 4 KB |
| 10M chunks at 1,024 dims | ~40 GB raw, ~60-80 GB with HNSW graph |
| Quantization | int8 = 4× smaller, binary = 32× smaller (rescore top results with full vectors) |
| Matryoshka embeddings | Truncate 3,072 → 256 dims with small quality loss: cheaper storage and search |
| Similarity | Cosine on normalized vectors (= dot product) |

### Choosing a vector database

| Need | Pick |
|---|---|
| Already on Postgres, < ~10-50M vectors | pgvector (HNSW) |
| Managed, no ops | Pinecone, or a managed Qdrant/Weaviate/Milvus |
| Hybrid + filters built in, self-hosted | Qdrant, Weaviate, Milvus |
| Huge scale, GPU indexing | Milvus |
| Prototype / < 100k vectors | FAISS flat in memory, or Chroma |
| Already on Elasticsearch/OpenSearch | Their kNN + BM25 |

### Production gotchas
- **Filtered search:** "top-10 where dept=HR" can return fewer than 10 if you filter *after* ANN. Use DBs that support pre-filtering / filtered HNSW.
- **Deletes:** HNSW deletes are often soft (tombstones); periodic compaction/rebuild needed.
- **Re-embedding cost:** budget it before choosing a bigger model; 10M chunks × 500 tokens = 5B tokens.
- **Write vs read load:** heavy ingestion can slow queries. Separate or batch writes.

### Interviewer follow-ups
- **"How would you choose an embedding model?"** Check MTEB (Massive Text Embedding Benchmark) retrieval scores as a shortlist, then evaluate 2-3 on *your* golden set; weigh dims (memory), cost, latency, languages, and whether data can leave your network.
- **"Would you fine-tune the embedding model?"** Only if evals show domain vocabulary is the problem and you have (query, relevant passage) pairs, e.g. from click logs. Often a reranker gives more for less.
- **"How do you upgrade the embedding model with zero downtime?"** Build a new index in parallel (blue/green), backfill, run evals, shadow traffic, flip an alias, keep the old index for rollback.

### Terms explained

**Cosine similarity.** Measures the angle between two vectors: 1 = same direction (same meaning), 0 = unrelated. *Example:* "reset password" vs "account recovery" ≈ 0.82; vs "parking rules" ≈ 0.12. If vectors are normalised to length 1, cosine = dot product, which is faster.

**Query/passage prefixes (E5, BGE).** Some models are trained to embed questions and documents slightly differently. You add `query: ` before questions and `passage: ` before chunks. Skipping this quietly lowers quality.

**Quantization (int8 / binary).**
*How:* store each number in the vector with fewer bits. float32 → int8 maps each value into 256 levels (4× smaller). Binary keeps only the sign (+/−) of each number (32× smaller).
*Rescoring:* search the small vectors to get the top 100 quickly, then re-score those 100 with the full-precision vectors and keep the best 10.
*Pros:* huge memory and speed savings. *Cons:* small recall loss, mostly recovered by rescoring.

**Matryoshka embeddings.**
*How:* the model is trained so the first N numbers of the vector are already a good embedding by themselves. You can keep only the first 256 of 3,072 dimensions.
*Example:* store 256-dim vectors for fast search, rescore with 3,072-dim for the final top results. *Pros:* flexible cost/quality. *Cons:* only works with models trained this way (e.g. OpenAI text-embedding-3, Nomic).

**Pre-filtering vs post-filtering.**
*Post-filtering:* find the top 10 nearest, *then* drop those not in dept=HR. You might end with 2 results, or 0.
*Pre-filtering / filtered search:* only consider vectors with dept=HR during the search, so you always get 10 valid results. Always use this for permissions.

**Tombstones and compaction.** Deleting from an ANN index usually just marks the vector as deleted (a tombstone) and skips it at search time. Compaction later rebuilds the index without them. Too many tombstones = slower search and lower recall.

**MTEB.** The Massive Text Embedding Benchmark: a public leaderboard of embedding models across tasks. Use its *retrieval* scores to shortlist, then test on your own data.

**Blue/green index.** Keep the live index ("blue") serving traffic while building a new one ("green") with the new model. Test green, then switch an alias so queries go to green. Roll back by switching the alias back.

<p class="nav">← Previous: <a href="02-extraction-and-chunking.md">2. Extraction and Chunking</a> &nbsp;|&nbsp; Next: <a href="04-tables-and-spreadsheets.md">4. Tables and Spreadsheets in RAG</a> →</p>

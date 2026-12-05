# 3. Embeddings and Vector Databases

<p class="crumb">RAG: From Basics to Production · Part 1: Foundations · Chapter 3 of 17 · <a href="README.md">Index</a></p>

**Concept.** An embedding model turns text into a vector so that **similar meaning ends up nearby**.

**Simple example.** "How do I reset my password?" and "Account recovery steps" share no words but sit close together. "Office parking rules" is far away.

**How it works**
- Nearness is a computed number (cosine similarity), in 768-3,072 dimensions instead of 2.
- Hosted (OpenAI, Cohere, Voyage) for quality without ops; self-host (BGE, E5) when data can't leave your network or volume is huge.
- Same model for queries and docs. Changing models means re-embedding everything, so version the index.
- **Weakness:** exact tokens (error codes, part numbers). That's why BM25 is added.

**Vector DBs:** Pinecone, Weaviate, Qdrant, Milvus; pgvector if you're on Postgres; FAISS flat for small corpora.
**Brute force** (compare against everything) is exact, and fine up to ~100k chunks. Beyond that, use **approximate nearest neighbour (ANN)**: IVF or HNSW.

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
| Query/doc asymmetry | Short question vs long passage | Models with query/document prefixes (E5: "query:" / "passage:"); HyDE |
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
- **"How would you choose an embedding model?"** Check MTEB retrieval scores as a shortlist, then evaluate 2-3 on *your* golden set; weigh dims (memory), cost, latency, languages, and whether data can leave your network.
- **"Would you fine-tune the embedding model?"** Only if evals show domain vocabulary is the problem and you have (query, relevant passage) pairs, e.g. from click logs. Often a reranker gives more for less.
- **"How do you upgrade the embedding model with zero downtime?"** Build a new index in parallel (blue/green), backfill, run evals, shadow traffic, flip an alias, keep the old index for rollback.

<p class="nav">← Previous: <a href="02-extraction-and-chunking.md">2. Extraction and Chunking</a> &nbsp;|&nbsp; Next: <a href="04-ivf-clustering.md">4. IVF: Clustering Index ("the Supermarket")</a> →</p>

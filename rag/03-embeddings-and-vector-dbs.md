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


<p class="nav">← Previous: <a href="02-extraction-and-chunking.md">2. Extraction and Chunking</a> &nbsp;|&nbsp; Next: <a href="04-ivf-clustering.md">4. IVF: Clustering Index ("the Supermarket")</a> →</p>

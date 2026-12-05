# 6. BM25 and the Inverted Index

<p class="crumb">RAG: From Basics to Production · Part 2: Finding the Right Chunks · Chapter 6 of 17 · <a href="README.md">Index</a></p>

**Concept.** BM25 is a **scoring formula** for keyword matching. The **inverted index** is the structure it runs on: like a textbook's back index, word → list of chunks.

**Simple example.** Search "error 5041". The index instantly returns the 7 chunks containing "5041", and BM25 orders them.

**BM25 asks three questions**
1. **How often** does the word appear in this chunk? (more is better, with diminishing returns)
2. **How rare** is the word overall? "password" is everywhere and counts little; "5041" is rare and counts a lot.
3. **How long** is the chunk? Two mentions in a short page beat two in a 100-page manual.

**Strength:** exact tokens (codes, names, IDs). **Weakness:** no idea that "password" ≈ "credentials".
HNSW is only for vectors; keyword search uses its own inverted index. In Postgres that's full-text search with a GIN index.

> **Say it:** "BM25 scores term frequency, rarity and length over an inverted index. It catches exact identifiers that embeddings miss."



<!-- deep -->

## Going deeper

### The formula (only if asked)
For each query term: `IDF(term) × (tf × (k1 + 1)) / (tf + k1 × (1 − b + b × docLen/avgDocLen))`, summed over terms.
- **k1** (≈1.2-2.0): how fast extra repeats stop helping (saturation).
- **b** (≈0.75): how much to penalise long documents (0 = none, 1 = full).

### Failure modes and fixes
| Failure | Example | Fix |
|---|---|---|
| Synonyms missed | "laptop" vs "notebook" | Hybrid with embeddings; synonym lists |
| Word forms | "running" vs "run" | Stemming / lemmatization in the analyzer |
| Tokenization breaks IDs | "SKU-88213" split into "sku" and "88213" | Custom analyzer that keeps IDs whole, or index both forms |
| Stop words matter | "To be or not to be" | Don't drop stop words for that field |
| Other languages | Chinese/Japanese have no spaces | Language-specific tokenizers |

### Learned sparse retrieval (good to name-drop)
**SPLADE** and similar models produce sparse vectors like BM25 but *learned*, so they add related terms ("laptop" also activates "notebook"). Keeps exact matching and the inverted index, gains some semantics. Milvus, Qdrant, Elasticsearch (ELSER) and Pinecone support sparse vectors.

### Interviewer follow-ups
- **"Why keep BM25 in 2026?"** It's cheap, explainable, needs no GPU, and still beats embeddings on exact identifiers, rare terms and out-of-domain jargon. Hybrid reliably beats either alone.
- **"How would you search across 50 languages?"** Multilingual embeddings for the dense side; per-language analyzers for BM25, or a learned multilingual sparse model.

<p class="nav">← Previous: <a href="05-hnsw-graph-index.md">5. HNSW: Graph Index ("Flight → Train → Taxi")</a> &nbsp;|&nbsp; Next: <a href="07-hybrid-search-rrf.md">7. Hybrid Search + Reciprocal Rank Fusion</a> →</p>

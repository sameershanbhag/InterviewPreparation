# 8. BM25 and the Inverted Index

<p class="crumb">RAG: From Basics to Production · Part 3: Finding the Right Chunks · Chapter 8 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** BM25 (Best Matching 25), Inverted index.
>
> **Recap from earlier chapters:** [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Embedding](03-embeddings-and-vector-dbs.md) (ch. 3) · [Vector database](03-embeddings-and-vector-dbs.md) (ch. 3) · [HNSW (Hierarchical Navigable Small World)](07-hnsw-graph-index.md) (ch. 7)
>
> **Used here before its own chapter (quick explainer):**
> - **Hybrid search**, explained fully in [ch. 9](09-hybrid-search-rrf.md): run keyword (BM25) and vector search side by side and merge the results.
> - **RRF (Reciprocal Rank Fusion)**, explained fully in [ch. 9](09-hybrid-search-rrf.md): merge ranked lists by position, not score: each item earns 1/(60 + rank) from every list.
<!-- /terms -->



**Concept.** BM25 (Best Matching 25) is a **scoring formula** for keyword matching. The **inverted index** is the structure it runs on: like a textbook's back index, word → list of chunks.

<!-- why -->
**Why it's called BM25 (Best Matching 25).** "BM" stands for Best Matching, a family of ranking functions from the Okapi information retrieval system (1980s-90s). 25 is simply the version number of the variant that worked best and became the standard.


**Simple example.** Search "error 5041". The index instantly returns the 7 chunks containing "5041", and BM25 orders them.

**BM25 asks three questions**
1. **How often** does the word appear in this chunk? (more is better, with diminishing returns)
2. **How rare** is the word overall? "password" is everywhere and counts little; "5041" is rare and counts a lot.
3. **How long** is the chunk? Two mentions in a short page beat two in a 100-page manual.

**Strength:** exact tokens (codes, names, IDs). **Weakness:** no idea that "password" ≈ "credentials".
HNSW (Hierarchical Navigable Small World) is only for vectors; keyword search uses its own inverted index. In Postgres that's full-text search with a GIN index.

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
**SPLADE** (SParse Lexical AnD Expansion model) and similar models produce sparse vectors like BM25 but *learned*, so they add related terms ("laptop" also activates "notebook"). Keeps exact matching and the inverted index, gains some semantics. Milvus, Qdrant, Elasticsearch (ELSER) and Pinecone support sparse vectors.

### Interviewer follow-ups
- **"Why keep BM25 in 2026?"** It's cheap, explainable, needs no GPU, and still beats embeddings on exact identifiers, rare terms and out-of-domain jargon. Hybrid reliably beats either alone.
- **"How would you search across 50 languages?"** Multilingual embeddings for the dense side; per-language analyzers for BM25, or a learned multilingual sparse model.

### Terms explained

**Analyzer / tokenizer.** The pipeline that turns text into index terms: lowercasing → splitting into tokens → removing stop words → stemming. Queries go through the same analyzer.
*Example:* "Running SHOES for Men" → `run`, `shoe`, `men`.

**Stemming vs lemmatization.** Stemming chops word endings with rules ("running" → "run", "studies" → "studi"). Lemmatization uses a dictionary to find the real base word ("studies" → "study", "better" → "good"). Stemming is faster; lemmatization is more accurate.

**Stop words.** Very common words ("the", "is", "of") often dropped to save space. Keep them when they carry meaning (song titles, "to be or not to be").

**IDF (inverse document frequency).** `log(total docs / docs containing the word)`. A word in 5 of 1M docs gets a high weight; a word in 900k docs gets almost none.

**SPLADE (learned sparse retrieval).**
*How:* a transformer reads the chunk and outputs weights for *vocabulary words*, including words that aren't in the text but are related. Stored in a normal inverted index.
*Example:* a chunk saying "notebook battery drains fast" gets weights for `notebook`, `battery`, `drain`, and also `laptop` and `power`. Now a query for "laptop battery" matches.
*Pros:* keyword-style precision plus some semantics. *Cons:* needs a model at ingestion and query time; bigger index than BM25.

<p class="nav">← Previous: <a href="07-hnsw-graph-index.md">7. HNSW: Graph Index ("Flight → Train → Taxi")</a> &nbsp;|&nbsp; Next: <a href="09-hybrid-search-rrf.md">9. Hybrid Search + Reciprocal Rank Fusion</a> →</p>

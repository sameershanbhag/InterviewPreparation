# 13. ColBERT: Late Interaction

<p class="crumb">RAG: From Basics to Production · Part 4: Making Retrieval Smarter · Chapter 13 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** ColBERT (Contextualized Late interaction over BERT).
>
> **Recap from earlier chapters:** [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Embedding](03-embeddings-and-vector-dbs.md) (ch. 3) · [Quantization](03-embeddings-and-vector-dbs.md) (ch. 3) · [ColPali (ColBERT + PaliGemma) / page-image retrieval](05-charts-images-slides-scans.md) (ch. 5) · [BM25 (Best Matching 25)](08-bm25-keyword-search.md) (ch. 8) · [Bi-encoder](11-bi-encoder-vs-cross-encoder.md) (ch. 11) · [Cross-encoder](11-bi-encoder-vs-cross-encoder.md) (ch. 11) · [Reranking](12-reranking.md) (ch. 12)
<!-- /terms -->



**Concept.** Keep **one vector per token** instead of one per document. Each query token finds its best-matching document token (MaxSim), and the scores are summed. It sits between a bi-encoder and a cross-encoder.

<!-- why -->
**Why it's called ColBERT (Contextualized Late interaction over BERT).** Token vectors are **contextualized** by a **BERT** (Bidirectional Encoder Representations from Transformers) encoder, and query and document only **interact late**, at the final scoring step.


![](diagrams/colbert.png)

**Simple example.** Query *"EU refund window"*. A single vector can wash out "EU". With ColBERT, "EU" must separately find "Europe" in the doc, so a doc missing the EU part scores lower.

**How it works**
- "Late" = query and doc are encoded separately (doc vectors precomputed), then interact at token level at the end.
- Better fine-grained matching than single vectors, cheaper than a cross-encoder.
- Cost: storage (a 300-token chunk = 300 vectors). ColBERTv2/PLAID compress this.
- Related: ColPali (ColBERT-style retrieval with PaliGemma) does the same on page images.

> **Say it:** "If single-vector recall isn't enough and a cross-encoder is too slow, ColBERT gives token-level matching with precomputed doc vectors, at the cost of storage."



<!-- deep -->

## Going deeper

### Numbers
- Storage: one 128-dim vector per token (ColBERTv2) vs one 768-1,024-dim vector per chunk. Raw, that's ~50-100× more; residual compression brings it to a few times larger.
- Speed: PLAID (Performance-optimized Late Interaction Driver) engine retrieves from millions of passages in tens of milliseconds.

### When to reach for it
| Situation | ColBERT? |
|---|---|
| Out-of-domain corpus where off-the-shelf embeddings do poorly | Yes, generalises well |
| Need better first-stage recall without an expensive reranker | Yes |
| Huge corpus, tight storage budget | Probably not |
| Visually rich PDFs (charts, slides) | ColPali (same idea on page images) |

### Interviewer follow-ups
- **"Where would ColBERT sit in your pipeline?"** Either as the first-stage retriever instead of single-vector dense search, or as a reranker over BM25 (Best Matching 25)/dense candidates (cheaper than a cross-encoder, better than a bi-encoder).
- **"What's MaxSim?"** For each query token, take the highest similarity to any document token, then sum over query tokens.

### Terms explained

**Residual compression (ColBERTv2).** Cluster all token vectors; store each token as "nearest centroid ID + a small, coarsely quantized difference (the residual)". Cuts storage roughly 6-10× with little quality loss.

**PLAID.** A search engine for ColBERT: first find candidate documents using only the centroid IDs (cheap), then compute exact MaxSim on the few that remain.

<p class="nav">← Previous: <a href="12-reranking.md">12. Reranking</a> &nbsp;|&nbsp; Next: <a href="14-prompt-assembly.md">14. Prompt Assembly (after retrieval)</a> →</p>

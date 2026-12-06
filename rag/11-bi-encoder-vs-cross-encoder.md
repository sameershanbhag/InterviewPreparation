# 11. Bi-encoder vs Cross-encoder (the Retrieval Accuracy Gap)

<p class="crumb">RAG: From Basics to Production · Part 4: Making Retrieval Smarter · Chapter 11 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Bi-encoder, Cross-encoder.
>
> **Recap from earlier chapters:** [Fine-tuning](01-rag-in-one-page.md) (ch. 1) · [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Embedding](03-embeddings-and-vector-dbs.md) (ch. 3) · [ANN (Approximate Nearest Neighbour)](03-embeddings-and-vector-dbs.md) (ch. 3) · [BM25 (Best Matching 25)](08-bm25-keyword-search.md) (ch. 8)
>
> **Used here before its own chapter (quick explainer):**
> - **Reranking**, explained fully in [ch. 12](12-reranking.md): a second pass that re-scores the top ~50 results with a cross-encoder and keeps the best ~5.
> - **ColBERT (Contextualized Late interaction over BERT)**, explained fully in [ch. 13](13-colbert-late-interaction.md): one vector per token; each query word finds its best-matching document word and the scores are summed.
<!-- /terms -->



**Concept.** Vector search uses a **bi-encoder**: query and document become vectors *separately*, so they never "see" each other. Results feel close but not right. A **cross-encoder** reads query and document *together* and judges real relevance, but is too slow to run on everything.

![](diagrams/bi_vs_cross.png)

**Simple example.** Query: *"Refund **after** 30 days?"* The bi-encoder's top hit is *"Refunds available **within** 30 days"* (similar words, opposite meaning). The cross-encoder spots "after" vs "within" and picks *"After 30 days, store credit only."*

**How it works**
- Bi-encoder: fast (milliseconds over millions), good at topic, misses negation and specifics.
- Cross-encoder: about 10-50 ms *per pair*, understands the relationship.
- Use both as a funnel: retrieve the top 50-100 with a bi-encoder (recall), rerank them with a cross-encoder (precision), send the top 5 to the LLM (Large Language Model).

![](diagrams/retrieve_rerank.png)

> **Say it:** "Embeddings are computed in isolation, so I retrieve wide with bi-encoder plus BM25 (Best Matching 25) for recall, then rerank the top 50 with a cross-encoder for precision."



<!-- deep -->

## Going deeper

### Why the gap exists (one level deeper)
A bi-encoder must squeeze a whole passage into one vector *before* it knows the question, so it can only keep a general summary. A cross-encoder runs full attention across question and passage tokens together, so "after" in the question can attend directly to "within" in the passage. Same reason a human skimming titles beats nobody, but reading the paragraph with the question in mind beats skimming.

### Numbers
| | Bi-encoder | Cross-encoder |
|---|---|---|
| Per query cost | 1 encoder pass + ANN (Approximate Nearest Neighbour) search | 1 pass **per candidate** |
| 50 candidates | ~10-50 ms total | ~50-200 ms on GPU (batched), seconds on CPU |
| Scales to | Billions | Hundreds per query |

### Interviewer follow-ups
- **"Can you skip the bi-encoder and only cross-encode?"** Only for tiny corpora. At 1M chunks it's 1M forward passes per query.
- **"Can you make the bi-encoder better instead?"** Fine-tune it on your query-passage pairs, use a bigger model, or use ColBERT (Contextualized Late interaction over BERT) (next chapter). The reranker is usually the bigger win per engineering hour.
- **"How do you train a cross-encoder?"** Pairs labelled relevant/not (from click logs, human labels or LLM judgments), including **hard negatives**: passages that look relevant but aren't.

### Terms explained

**Hard negatives.** Training examples that *look* relevant but aren't. *Example:* for "refund after 30 days", the passage "refunds within 30 days" is a hard negative. Training on these teaches the model the fine distinctions; random negatives ("office parking") teach almost nothing.

**Full attention (why the cross-encoder sees more).** In a transformer, every token can look at every other token. When question and passage are fed in together, the word "after" in the question can directly compare itself with "within" in the passage. A bi-encoder never has both in the same input.

<p class="nav">← Previous: <a href="10-query-techniques.md">10. Query-side Techniques</a> &nbsp;|&nbsp; Next: <a href="12-reranking.md">12. Reranking</a> →</p>

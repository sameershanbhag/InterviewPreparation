# Glossary: Acronyms and Metrics

Every acronym and metric used in this repo, with its full form, a one-line meaning, and where it is explained. Metrics (Recall@k, MRR, p95...) are in the second table. If an interviewer asks "what does HNSW stand for?", it's here.

| Acronym | Full form | What it means | Explained in |
|---|---|---|---|
| **2PC** | Two-Phase Commit | Distributed transaction protocol: everyone prepares, then everyone commits. | [System Design ch. 7](ai-system-design/07-saga.md) |
| **ACL** | Access Control List | Who is allowed to see a document or chunk. | [RAG ch. 16](rag/16-design-a-production-rag.md) |
| **ANN** | Approximate Nearest Neighbour | Finding almost-certainly-nearest vectors much faster than checking all of them. | [RAG ch. 3](rag/03-embeddings-and-vector-dbs.md) |
| **APS** | Adaptive Prediction Sets | Conformal method that adds labels until enough probability is covered. | [System Design ch. 11](ai-system-design/11-conformal-prediction.md) |
| **AST** | Abstract Syntax Tree | A parsed tree of code structure, used to split code cleanly. |  |
| **BERT** | Bidirectional Encoder Representations from Transformers | A classic transformer encoder model family used for embeddings and rerankers. | [RAG ch. 13](rag/13-colbert-late-interaction.md) |
| **BGE** | BAAI General Embedding | Open embedding and reranker models from the Beijing Academy of AI. | [RAG ch. 3](rag/03-embeddings-and-vector-dbs.md) |
| **BM25** | Best Matching 25 | Classic keyword relevance formula (term frequency, rarity, length). | [RAG ch. 8](rag/08-bm25-keyword-search.md) |
| **CDC** | Change Data Capture | Streaming a source system's changes so only edits get reprocessed. | [RAG ch. 16](rag/16-design-a-production-rag.md) |
| **CI** | Continuous Integration | Automatic checks (tests, evals) on every change. |  |
| **CLIP** | Contrastive Language-Image Pre-training | OpenAI model that puts images and text in one vector space. | [RAG ch. 5](rag/05-charts-images-slides-scans.md) |
| **ColBERT** | Contextualized Late interaction over BERT | One vector per token; match query tokens to their best document tokens. | [RAG ch. 13](rag/13-colbert-late-interaction.md) |
| **ColPali** | ColBERT-style retrieval with PaliGemma | Late-interaction retrieval over page images using the PaliGemma vision model. | [RAG ch. 5](rag/05-charts-images-slides-scans.md) |
| **ColQwen** | ColBERT-style retrieval with Qwen2-VL | Like ColPali, built on the Qwen2-VL vision model. | [RAG ch. 5](rag/05-charts-images-slides-scans.md) |
| **CQRS** | Command Query Responsibility Segregation | Separate write models from read-optimised models. | [System Design ch. 6](ai-system-design/06-cqrs.md) |
| **DLQ** | Dead-Letter Queue | Where repeatedly failing messages are parked for inspection. | [RAG ch. 16](rag/16-design-a-production-rag.md) |
| **DP** | Differential Privacy | Noise-based guarantee that one person's data can't be inferred. | [System Design ch. 9](ai-system-design/09-differential-privacy.md) |
| **DP-SGD** | Differentially Private Stochastic Gradient Descent | Training with clipped, noised gradients for privacy. | [System Design ch. 9](ai-system-design/09-differential-privacy.md) |
| **E5** | EmbEddings from bidirEctional Encoder rEpresentations | Microsoft's open embedding model family. | [RAG ch. 3](rag/03-embeddings-and-vector-dbs.md) |
| **EAGLE** | Extrapolation Algorithm for Greater Language-model Efficiency | A strong speculative decoding method. | [System Design ch. 3](ai-system-design/03-speculative-decoding.md) |
| **ECE** | Expected Calibration Error | Average gap between stated confidence and actual accuracy. | [System Design ch. 10](ai-system-design/10-calibration.md) |
| **FAISS** | Facebook AI Similarity Search | Meta's open-source vector search library. | [RAG ch. 3](rag/03-embeddings-and-vector-dbs.md) |
| **GDPR** | General Data Protection Regulation | EU privacy law, including the right to deletion. | [System Design ch. 9](ai-system-design/09-differential-privacy.md) |
| **GPU** | Graphics Processing Unit | The accelerator chips models run on. |  |
| **HNSW** | Hierarchical Navigable Small World | Layered graph index for fast vector search. | [RAG ch. 7](rag/07-hnsw-graph-index.md) |
| **HyDE** | Hypothetical Document Embeddings | Search with an LLM-written fake answer instead of the question. | [RAG ch. 10](rag/10-query-techniques.md) |
| **IDF** | Inverse Document Frequency | How rare a word is across the collection; rarer = more weight. | [RAG ch. 8](rag/08-bm25-keyword-search.md) |
| **IVF** | Inverted File index | Cluster-based vector index: search only the nearest clusters. | [RAG ch. 6](rag/06-ivf-clustering.md) |
| **KV** | Key-Value | Saved per-token attention state that lets a model skip recomputing a prompt. | [System Design ch. 2](ai-system-design/02-prefix-caching.md) |
| **LLM** | Large Language Model | A model like Claude or GPT that reads and writes text. | [RAG ch. 1](rag/01-rag-in-one-page.md) |
| **LRU** | Least Recently Used | Cache eviction: drop what was used longest ago. |  |
| **MMR** | Maximal Marginal Relevance | Pick results that are relevant but not duplicates of each other. | [RAG ch. 12](rag/12-reranking.md) |
| **MRR** | Mean Reciprocal Rank | Average of 1/rank of the first correct result. | [RAG ch. 15](rag/15-rag-evaluation.md) |
| **MTEB** | Massive Text Embedding Benchmark | Public leaderboard comparing embedding models. | [RAG ch. 3](rag/03-embeddings-and-vector-dbs.md) |
| **nDCG** | normalized Discounted Cumulative Gain | Ranking quality metric that rewards relevant results near the top. | [RAG ch. 15](rag/15-rag-evaluation.md) |
| **NLI** | Natural Language Inference | Deciding whether one text entails, contradicts or is neutral to another. | [RAG ch. 14](rag/14-prompt-assembly.md) |
| **OCR** | Optical Character Recognition | Turning images of text into text. | [RAG ch. 2](rag/02-extraction-and-chunking.md) |
| **PII** | Personally Identifiable Information | Names, emails, IDs, card numbers and similar. | [System Design ch. 9](ai-system-design/09-differential-privacy.md) |
| **PLAID** | Performance-optimized Late Interaction Driver | Fast search engine for ColBERT indexes. | [RAG ch. 13](rag/13-colbert-late-interaction.md) |
| **PQ** | Product Quantization | Compress vectors by splitting them into parts and storing a short code for each. | [RAG ch. 6](rag/06-ivf-clustering.md) |
| **QoQ** | Quarter over Quarter | Change from one quarter to the next. |  |
| **QPS** | Queries Per Second | Request throughput. | [System Design ch. 1](ai-system-design/01-ai-system-design-framework.md) |
| **RAG** | Retrieval-Augmented Generation | Fetch relevant documents at question time and add them to the prompt. | [RAG ch. 1](rag/01-rag-in-one-page.md) |
| **RAPTOR** | Recursive Abstractive Processing for Tree-Organized Retrieval | Retrieval over a tree of recursive cluster summaries. | [RAG ch. 19](rag/19-pageindex-vectorless-rag.md) |
| **RRF** | Reciprocal Rank Fusion | Merge ranked lists using 1/(k + rank). | [RAG ch. 9](rag/09-hybrid-search-rrf.md) |
| **SGD** | Stochastic Gradient Descent | The standard way neural networks are trained, step by step on small batches. |  |
| **SigLIP** | Sigmoid Loss for Language-Image Pre-training | Google's improved CLIP-style model. | [RAG ch. 5](rag/05-charts-images-slides-scans.md) |
| **SKU** | Stock Keeping Unit | A product identifier code. |  |
| **SLA** | Service Level Agreement | A promised target, e.g. 99.9% uptime or p95 < 2 s. |  |
| **SLO** | Service Level Objective | An internal target metric, e.g. 95% of edits searchable in 15 minutes. |  |
| **SPLADE** | SParse Lexical AnD Expansion model | Learned sparse retrieval that adds related words to keyword search. | [RAG ch. 8](rag/08-bm25-keyword-search.md) |
| **SQL** | Structured Query Language | The language for querying relational databases. |  |
| **TF-IDF** | Term Frequency - Inverse Document Frequency | Word weight = how often in this doc × how rare across all docs. | [RAG ch. 8](rag/08-bm25-keyword-search.md) |
| **TTFT** | Time To First Token | Latency until the first word of the answer appears. | [System Design ch. 2](ai-system-design/02-prefix-caching.md) |
| **TTL** | Time To Live | How long a cached item stays valid. |  |
| **ViDoRe** | Visual Document Retrieval benchmark | Benchmark for retrieving the right page from page images. | [RAG ch. 5](rag/05-charts-images-slides-scans.md) |
| **VLM** | Vision-Language Model | An LLM that can also read images. | [RAG ch. 5](rag/05-charts-images-slides-scans.md) |

**Names that aren't acronyms but are often asked about:**
- **Bulkhead:** named after the watertight walls in a ship's hull.
- **Canary release:** named after the canaries coal miners carried as an early gas warning.
- **Saga:** from a 1987 database paper; a long transaction told as a sequence of steps.
- **Backpressure:** from fluid pipes, where a blockage pushes pressure back upstream.
- **PageIndex:** VectifyAI's product name; it builds a page-level index (a table-of-contents tree) instead of vectors.
- **Matryoshka embeddings:** named after Russian nesting dolls; smaller embeddings nest inside the larger one.
- **Medusa:** speculative decoding with several prediction "heads", after the many-headed Medusa of Greek myth.

## Metrics

| Metric | What it measures | Worked example | Explained in |
|---|---|---|---|
| **Recall@k** (also hit rate@k) | Share of questions with at least one correct chunk in the top k results | Right chunk in top 5 for 82 of 100 questions → Recall@5 = 0.82 | [RAG ch. 15](rag/15-rag-evaluation.md) |
| **Precision@k** | Share of the top k results that are relevant | 2 relevant in top 5 → 0.4 | [RAG ch. 15](rag/15-rag-evaluation.md) |
| **MRR** (Mean Reciprocal Rank) | Average of 1 / rank of the first correct result | Ranks 1, 3, not found → (1 + 0.33 + 0) / 3 = 0.44 | [RAG ch. 15](rag/15-rag-evaluation.md) |
| **nDCG@k** (normalized Discounted Cumulative Gain) | Ranking quality with graded relevance; top positions count more | Correct only at rank 3 → 0.5; at rank 1 → 1.0 | [RAG ch. 15](rag/15-rag-evaluation.md) |
| **Faithfulness / groundedness** | Share of answer claims supported by retrieved text | 3 of 4 claims supported → 0.75 | [RAG ch. 15](rag/15-rag-evaluation.md) |
| **Answer relevance** | Does the answer address the question (0-1, judge-scored) | Answers "how" but not "by when" → lower | [RAG ch. 15](rag/15-rag-evaluation.md) |
| **Answer correctness** | Matches the reference answer | Wrong deadline → incorrect | [RAG ch. 15](rag/15-rag-evaluation.md) |
| **p50 / p95 / p99 latency** | The time that 50% / 95% / 99% of requests beat | 95th of 100 sorted times is 2.8 s → p95 = 2.8 s | [System Design ch. 1](ai-system-design/01-ai-system-design-framework.md) |
| **TTFT** (Time To First Token) | Time until the first word of the answer appears | 0.8 s TTFT, 5.8 s total with streaming | [System Design ch. 1](ai-system-design/01-ai-system-design-framework.md) |
| **QPS** (Queries Per Second) | Request throughput | 2M a day ÷ 86,400 ≈ 23 QPS average | [System Design ch. 1](ai-system-design/01-ai-system-design-framework.md) |
| **Cost per query** | Token cost of one request | 4k in + 400 out at $3/$15 per M = $0.018 | [System Design ch. 1](ai-system-design/01-ai-system-design-framework.md) |
| **Cache hit rate** | Share of requests served from cache | 700 of 1,000 → 70% | [System Design ch. 2](ai-system-design/02-prefix-caching.md) |
| **Acceptance rate** | Share of drafted tokens accepted in speculative decoding | 14 of 20 → 70% | [System Design ch. 3](ai-system-design/03-speculative-decoding.md) |
| **ECE** (Expected Calibration Error) | Average gap between confidence and accuracy | Says 90%, right 70% → 20-point gap | [System Design ch. 10](ai-system-design/10-calibration.md) |
| **Coverage** | How often the true answer is inside a prediction set | 452 of 500 → 90.4% | [System Design ch. 11](ai-system-design/11-conformal-prediction.md) |

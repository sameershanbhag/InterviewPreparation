# 1. RAG in One Page

<p class="crumb">RAG: From Basics to Production · Part 1: Foundations · Chapter 1 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** RAG (Retrieval-Augmented Generation), Fine-tuning, Agentic retrieval.
>
> **Used here before its own chapter (quick explainer):**
> - **Chunk / chunking**, explained fully in [ch. 2](02-extraction-and-chunking.md): splitting documents into small pieces (e.g. ~500 tokens) that can be searched and pasted into a prompt.
> - **Contextual retrieval**, explained fully in [ch. 2](02-extraction-and-chunking.md): an LLM writes a short "what this chunk is about" note that is added to each chunk before indexing.
> - **Small-to-big / parent retrieval**, explained fully in [ch. 2](02-extraction-and-chunking.md): search small chunks for precision, then give the LLM the larger section they came from.
> - **Embedding**, explained fully in [ch. 3](03-embeddings-and-vector-dbs.md): a list of numbers representing a text's meaning; similar meanings get nearby vectors ("reset password" ≈ "account recovery").
> - **Text-to-SQL**, explained fully in [ch. 4](04-tables-and-spreadsheets.md): the LLM writes a SQL query from a question, the database runs it, and the LLM explains the result.
> - **BM25 (Best Matching 25)**, explained fully in [ch. 8](08-bm25-keyword-search.md): classic keyword search scoring: ranks chunks containing the query's words, weighting rare words most. Searching "error 5041" ranks chunks that literally contain "5041" first.
> - **Hybrid search**, explained fully in [ch. 9](09-hybrid-search-rrf.md): run keyword (BM25) and vector search side by side and merge the results.
> - **RRF (Reciprocal Rank Fusion)**, explained fully in [ch. 9](09-hybrid-search-rrf.md): merge ranked lists by position, not score: each item earns 1/(60 + rank) from every list.
> - **Query rewriting**, explained fully in [ch. 10](10-query-techniques.md): turn a follow-up like "what about annual?" into a standalone search query.
> - **Reranking**, explained fully in [ch. 12](12-reranking.md): a second pass that re-scores the top ~50 results with a cross-encoder and keeps the best ~5.
> - **Grounding**, explained fully in [ch. 14](14-prompt-assembly.md): instructing and checking that the answer uses only the provided documents.
> - **Recall@k**, explained fully in [ch. 15](15-rag-evaluation.md): out of all test questions, the share where at least one correct chunk appears in the top k results ("@k" = "looking at the top k"). Example: 100 questions, the right chunk is in the top 5 for 82 of them → Recall@5 = 0.82. It matters because the LLM can only use what you retrieve. Also called hit rate@k.
> - **ACL (Access Control List) filtering**, explained fully in [ch. 16](16-design-a-production-rag.md): access-control lists on each chunk, used as a search filter so users only retrieve what they may see.
> - **TTFT (Time To First Token)** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): time from sending a request until the first word of the answer appears. Example: 0.9 s TTFT, then streaming; users perceive this as the response time.
> - **QPS (Queries Per Second)** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): how many requests arrive per second. Example: 4.3M requests a day ≈ 50 QPS on average; peaks are often 2-3× that.
> - **Cost per query** ([AI System Design ch. 1](../ai-system-design/01-ai-system-design-framework.md)): (input tokens × input price + output tokens × output price) for one request. Example: 4,000 in + 400 out at $3 / $15 per million tokens = $0.012 + $0.006 = $0.018.
<!-- /terms -->



**Concept.** A model only knows its weights plus its prompt. Instead of retraining when documents change, **retrieve** the relevant pieces at question time and **paste them into the prompt**.

<!-- why -->
**RAG = Retrieval-Augmented Generation:** the model's **generation** is **augmented** with documents found by **retrieval**.


![](diagrams/rag_pipeline.png)

**Two halves**
- **Offline (ingestion):** extract → chunk → embed → index (vector + BM25 (Best Matching 25)).
- **Online (query):** rewrite → hybrid retrieve → fuse (RRF (Reciprocal Rank Fusion)) → rerank → assemble prompt → answer with citations.

**Default stack:** recursive or heading chunking + hybrid search + reranker. Add query rewriting for chat. Add contextual retrieval or small-to-big if evals show retrieval misses.

> **Say it:** "Offline I extract, chunk, embed and index into vector and BM25; online I rewrite, retrieve hybrid, fuse, rerank and generate a grounded, cited answer."



<!-- deep -->

## Going deeper

### RAG vs the alternatives (you'll be asked "why RAG?")

| Option | Use it when | Weakness |
|---|---|---|
| **Prompt stuffing / long context** | A few documents, under ~100k tokens, low QPS (Queries Per Second) | Cost per query grows with doc size; no access control; quality drops with length |
| **RAG** | Large or changing corpus, need citations, per-user permissions | Retrieval can miss; more moving parts |
| **Fine-tuning** | Teach format, tone, domain style, or a narrow task | Bad at facts that change; expensive to update; no citations |
| **Tools / SQL** | Answer lives in structured data ("revenue last quarter") | Needs schemas and query generation |
| **Agentic RAG** | Multi-hop questions that need several lookups | Slower, harder to evaluate |

**Rule:** facts that change → RAG. Behaviour and format → fine-tune. Numbers in a database → tools. Most real systems combine them.

### Where RAG systems actually fail (the map for the rest of this book)

| Stage | Typical failure | Example | Chapter |
|---|---|---|---|
| Extraction | Table becomes word soup; scanned page has no text | Price list unreadable | 2, 4-5 |
| Visuals | Chart, slide or scan has no extractable text | "Pipeline by stage" chart is invisible to search | 5 |
| Chunking | Answer split across chunks; chunk loses context | "Deadline: March 3" sits in the chunk after the matching one | 2 |
| Embedding | Exact codes and names missed | "Error 5041" not found | 3, 8 |
| Retrieval | Right doc not in top-k | Recall@10 = 0.6 | 6-9 |
| Ranking | Right chunk retrieved but at #9 | LLM (Large Language Model) never sees it | 11-12 |
| Generation | Model ignores context or invents | Answers from training data | 14 |
| Freshness / ACL (Access Control List) | Stale or forbidden content | Shows last year's policy, or HR files to an intern | 16-17 |

**Debug rule of thumb:** first check whether the right chunk was retrieved at all. If not, it's a retrieval problem, and prompt tweaks won't fix it.

### Interviewer follow-ups

- **"Why not just use a 1M-token context window?"** Cost and latency scale with every query; accuracy degrades with length (RULER shows 15-30% drops by 128k); no per-user access control; can't fit a real enterprise corpus anyway. Long context is great *after* retrieval, to fit more of the right material.
- **"When would you not use RAG?"** Small static corpus (just put it in the prompt), purely structured data (SQL), or when you need a new skill rather than knowledge (fine-tune).
- **"What's the single biggest quality lever?"** Retrieval quality, usually hybrid search plus a reranker, then chunking. Measure recall before touching prompts.

### Numbers to have ready

| Thing | Typical value |
|---|---|
| Chunk size | 300-800 tokens, 10-20% overlap |
| Retrieve | top 20-100 candidates |
| Send to LLM | 3-8 chunks after reranking |
| Retrieval latency | 20-100 ms |
| Reranking 50 pairs | 50-200 ms |
| End-to-end first token | 1-2 s |

### Terms explained

**Fine-tuning.** Continue training a model on your own examples (e.g. 5,000 support replies in your tone) so its weights change. Good for style, format and narrow tasks; bad for facts that change, because you'd have to retrain every time.

**Agentic RAG.**
*How:* the LLM runs a loop: decide what to search → read results → decide if it has enough → search again or answer.
*Example:* "Which of our German suppliers were late last quarter, and what penalties do their contracts allow?" → search delivery reports → get 3 supplier names → search each contract for penalty clauses → answer.
*Pros:* handles multi-step questions. *Cons:* slower, costlier, harder to test.

**Tools / SQL route.** The LLM writes a database query (text-to-SQL) or calls an API instead of searching documents. Best when the answer is a number in a table.

<p class="nav">Next: <a href="02-extraction-and-chunking.md">2. Extraction and Chunking</a> →</p>

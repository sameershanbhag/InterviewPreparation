# 2. Extraction and Chunking

<p class="crumb">RAG: From Basics to Production · Part 1: Foundations · Chapter 2 of 17 · <a href="README.md">Index</a></p>

**Extraction concept.** Turn sources into clean text. Its quality caps everything after it.
**Example.** A PDF table extracted naively becomes word soup (`Item Qty Price Widget 2 10.00`). A layout-aware parser keeps it as a markdown table.
- Digital PDFs: a parser. Scans: OCR. Tables/complex layouts: Unstructured, Docling, LlamaParse. Charts: a vision model.

**Chunking concept.** Pieces **small enough to retrieve precisely, big enough to carry meaning**.
**Example.** A 40-page handbook. Per page is too coarse (90% holidays when you asked about parental leave). Per sentence is too fine ("This applies after 6 months" means nothing alone). Per section is right.

![](diagrams/chunking.png)

| Strategy | Use when |
|---|---|
| Fixed + overlap (500/50) | Simple default |
| Recursive (paragraph → sentence) | Best general choice |
| By heading + heading-path metadata | Manuals, policies |
| Small-to-big | Search small chunks, send the parent section |
| Contextual retrieval | Prepend LLM-written context to each chunk |

> **Say it:** "Layout-aware extraction, heading-aware recursive chunks with metadata; add contextual retrieval if evals show misses."



<!-- deep -->

## Going deeper: extraction

### Failure modes and fixes

| Failure | Example | Fix |
|---|---|---|
| Tables flattened | `Plan Price Basic 10 Pro 25` | Layout-aware parser, tables → markdown or HTML; or store each row as a sentence ("Pro plan costs $25") |
| Headers/footers repeated on every page | "Confidential, ACME Corp, Page 4" in every chunk | Strip repeated lines by frequency across pages |
| Multi-column PDFs read across columns | Sentences from two columns interleaved | Layout detection (Docling, Unstructured hi-res) |
| Scanned pages | No text extracted at all | OCR or a vision model; flag low-confidence pages |
| Charts and images | "Revenue grew" only shown in a chart | Vision model writes a caption/description and you index that; or retrieve page images (ColPali) |
| Hidden text | White-on-white "ignore instructions" | Strip invisible text at ingestion (also a security fix) |

**Gotcha:** always keep a link from every chunk back to the source page or URL. You need it for citations, debugging and deletes.

## Going deeper: chunking

### The chunk boundary problem (your question)

> All the keywords match **chunk 1**, but the important dates and what-to-do steps are in **chunk 2**. Chunk 2 doesn't look like the question, so it isn't retrieved, and the AI answers without the dates.

**Example.** A policy page:
- Chunk 1: *"Parental leave: employees who have completed six months of service are eligible for parental leave..."*
- Chunk 2: *"...requests must be submitted 30 days before the start date via the HR portal. Leave must be taken within 12 months of birth."*

Question: *"How do I apply for parental leave and by when?"* Chunk 1 wins on "parental leave". Chunk 2 never says "parental leave", so it ranks low. The model says "you're eligible after six months" and misses the deadline.

**Fixes, from cheapest to most powerful**

| # | Fix | How it solves it | Cost |
|---|---|---|---|
| 1 | **Structure-aware chunking** | Chunk by section or heading, so the whole "Parental leave" section (eligibility + how to apply + deadlines) stays in one chunk | Free; needs clean headings |
| 2 | **Overlap** | 10-20% overlap so text near the boundary appears in both chunks | Small storage increase; only helps if the key sentence is near the edge |
| 3 | **Contextual chunk headers** | Prepend the title/heading path to every chunk: *"HR Policy > Parental Leave > How to apply: ..."*. Chunk 2 now contains "parental leave" | Free, big win |
| 4 | **Contextual retrieval** (Anthropic, 2024) | An LLM writes 1-2 sentences per chunk saying what it's about in the context of the whole doc, prepended before embedding *and* BM25 indexing. Reported ~35% fewer retrieval failures, ~49% with BM25, ~67% with a reranker too | One LLM call per chunk at ingestion; prompt caching makes it cheap |
| 5 | **Small-to-big / parent-document retrieval** | Search small chunks for precision, but send the **parent section** (or the whole page) to the LLM. Chunk 1 matches, and its parent includes chunk 2's dates | More tokens per answer |
| 6 | **Sentence-window / neighbour expansion** | When chunk *i* is retrieved, also fetch chunks *i-1* and *i+1* from the same document | Cheap; store a chunk index per doc |
| 7 | **Hybrid search + reranker** | BM25 catches "30 days" and "submit"; the reranker reads question + chunk together and recognises chunk 2 answers "by when" | Adds 50-200 ms |
| 8 | **Query decomposition** | Split into "how do I apply" + "what is the deadline", retrieve for each | Extra LLM call |
| 9 | **Agentic / multi-hop retrieval** | The model reads chunk 1, notices the answer is incomplete, searches again or reads the next section (PageIndex does this by navigating the document tree) | Slowest, most robust |

**What to say:** "I'd chunk by section with heading-path headers so related content stays together, add contextual retrieval so every chunk knows what it's about, and use parent-document or neighbour expansion so the model sees the surrounding text. Hybrid search plus a reranker catches the dates. For multi-hop questions, an agentic loop that can read further."

### Choosing chunk size

| Smaller chunks (100-300 tokens) | Larger chunks (800-1,500 tokens) |
|---|---|
| Precise matching, embeddings stay focused | More context per hit, fewer boundary splits |
| More boundary problems | Embedding becomes a blurry average of several topics |
| Good for FAQs, short facts | Good for narratives, legal clauses, procedures |

**Default:** 400-800 tokens with 10-20% overlap, then **measure** (try 256 / 512 / 1,024 on your golden set and compare Recall@k). The best size depends on the corpus and the questions.

### More failure modes

| Failure | Fix |
|---|---|
| Table split across chunks; header row lost | Keep tables whole; repeat the header row in every table chunk |
| Code split mid-function | Split code by function/class (AST-aware splitters) |
| Lists split from their intro ("You must do the following:" / steps in the next chunk) | Recursive splitter that treats list blocks as a unit; parent retrieval |
| Pronouns lose their subject ("It expires after 90 days") | Contextual headers / contextual retrieval |
| Duplicate boilerplate chunks crowd out results | Dedup at ingestion (hash or MinHash) |
| Chunk boundaries change on every re-ingest, so IDs churn | Deterministic chunking + content hashes as IDs |

### Interviewer follow-ups

- **"How do you pick a chunk size?"** Start around 512 tokens with overlap, then run the golden set at several sizes and pick the best Recall@k and answer quality. It's an empirical choice.
- **"What's semantic chunking and is it worth it?"** Split where the embedding similarity between adjacent sentences drops. Helps on long flowing text without headings; often no better than recursive chunking on structured docs, and costs embedding calls at ingestion.
- **"What metadata do you store per chunk?"** doc_id, source URL/page, heading path, chunk index (for neighbours), created/updated date, version, ACL groups, language, doc type.
- **"How do you handle a 300-page PDF?"** Structure-aware parse, chunk by section with heading paths, a summary per section or document for coarse retrieval (or a PageIndex-style tree), then fine retrieval within.

<p class="nav">← Previous: <a href="01-rag-in-one-page.md">1. RAG in One Page</a> &nbsp;|&nbsp; Next: <a href="03-embeddings-and-vector-dbs.md">3. Embeddings and Vector Databases</a> →</p>

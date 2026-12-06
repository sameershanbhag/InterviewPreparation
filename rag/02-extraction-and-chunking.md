# 2. Extraction and Chunking

<p class="crumb">RAG: From Basics to Production · Part 1: Foundations · Chapter 2 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Chunk / chunking, OCR (Optical Character Recognition), Contextual retrieval, Small-to-big / parent retrieval.
>
> **Recap from earlier chapters:** [RAG (Retrieval-Augmented Generation)](01-rag-in-one-page.md) (ch. 1) · [Agentic retrieval](01-rag-in-one-page.md) (ch. 1)
>
> **Used here before its own chapter (quick explainer):**
> - **Embedding**, explained fully in [ch. 3](03-embeddings-and-vector-dbs.md): a list of numbers representing a text's meaning; similar meanings get nearby vectors ("reset password" ≈ "account recovery").
> - **Vector database**, explained fully in [ch. 3](03-embeddings-and-vector-dbs.md): a database that stores embeddings and finds the nearest ones to a query vector.
> - **VLM (Vision-Language Model)**, explained fully in [ch. 5](05-charts-images-slides-scans.md): an LLM that can read images, e.g. describe a chart or read a scanned page.
> - **ColPali (ColBERT + PaliGemma) / page-image retrieval**, explained fully in [ch. 5](05-charts-images-slides-scans.md): search screenshots of pages directly with a vision model, no OCR needed.
> - **BM25 (Best Matching 25)**, explained fully in [ch. 8](08-bm25-keyword-search.md): classic keyword search scoring: ranks chunks containing the query's words, weighting rare words most. Searching "error 5041" ranks chunks that literally contain "5041" first.
> - **Hybrid search**, explained fully in [ch. 9](09-hybrid-search-rrf.md): run keyword (BM25) and vector search side by side and merge the results.
> - **Reranking**, explained fully in [ch. 12](12-reranking.md): a second pass that re-scores the top ~50 results with a cross-encoder and keeps the best ~5.
> - **ColBERT (Contextualized Late interaction over BERT)**, explained fully in [ch. 13](13-colbert-late-interaction.md): one vector per token; each query word finds its best-matching document word and the scores are summed.
> - **Recall@k**, explained fully in [ch. 15](15-rag-evaluation.md): out of all test questions, the share where at least one correct chunk appears in the top k results ("@k" = "looking at the top k"). Example: 100 questions, the right chunk is in the top 5 for 82 of them → Recall@5 = 0.82. It matters because the LLM can only use what you retrieve. Also called hit rate@k.
> - **Golden set**, explained fully in [ch. 15](15-rag-evaluation.md): a fixed set of test questions with known correct sources/answers, used to score every change.
> - **ACL (Access Control List) filtering**, explained fully in [ch. 16](16-design-a-production-rag.md): access-control lists on each chunk, used as a search filter so users only retrieve what they may see.
> - **PageIndex**, explained fully in [ch. 19](19-pageindex-vectorless-rag.md): retrieval without vectors: an LLM navigates a document's table-of-contents tree to the right pages.
> - **Prefix caching** ([AI System Design ch. 2](../ai-system-design/02-prefix-caching.md)): reuse the computed state for an identical prompt beginning (e.g. the system prompt) across requests.
<!-- /terms -->



**Extraction concept.** Turn sources into clean text. Its quality caps everything after it.
**Example.** A PDF table extracted naively becomes word soup (`Item Qty Price Widget 2 10.00`). A layout-aware parser keeps it as a markdown table.
- Digital PDFs: a parser. Scans: OCR (Optical Character Recognition). Tables/complex layouts: Unstructured, Docling, LlamaParse. Charts: a vision model.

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

### Each chunking strategy explained

We'll use the same mini document for every strategy:

```
# Leave Policy
## Parental Leave
Employees with six months of service are eligible for 16 weeks of paid parental leave.
Leave can be split into two blocks.
### How to apply
Submit the request in the HR portal at least 30 days before the start date.
Your manager approves within 5 working days.
## Sick Leave
Employees get 10 paid sick days per year. A doctor's note is needed after 3 days.
```

#### 1. Fixed-size + overlap

**How it works**
1. Pick a size (e.g. 500 tokens) and an overlap (e.g. 50 tokens).
2. Cut the text every 500 tokens, ignoring sentences and headings.
3. Start each new chunk 50 tokens *before* the previous one ended, so the edge text appears in both chunks.

**Mini example** (size 25 words, overlap 5 words, to keep it small):
```
Chunk 1: "Leave Policy Parental Leave Employees with six months of service are eligible
          for 16 weeks of paid parental leave. Leave can be split into two blocks. How"
Chunk 2: "into two blocks. How to apply Submit the request in the HR portal at least
          30 days before the start date. Your manager approves within"
Chunk 3: "Your manager approves within 5 working days. Sick Leave Employees get 10 paid
          sick days per year ..."
```
Notice chunk 2 has no mention of "parental leave", and chunk 3 mixes parental leave approval with sick leave.

- **Pros:** trivial to implement, predictable chunk sizes, works on any text.
- **Cons:** cuts through sentences and sections; mixes topics; the boundary problem is worst here. Overlap only helps if the key sentence is near the edge.
- **Use it for:** a first prototype, or text with no structure at all (transcripts, logs).

#### 2. Recursive splitting

**How it works**
1. Give it a list of separators in priority order: blank line (paragraph) → newline → sentence end (". ") → space → character.
2. Try to split on the first separator. Any piece still bigger than the size limit gets split again with the next separator, and so on.
3. Merge small neighbouring pieces back together until they're close to the size limit.

So it breaks at the most natural boundary that keeps chunks under the limit, and only cuts mid-sentence as a last resort.

**Mini example** (limit ~30 words):
```
Chunk 1: "Employees with six months of service are eligible for 16 weeks of paid parental
          leave. Leave can be split into two blocks."
Chunk 2: "Submit the request in the HR portal at least 30 days before the start date.
          Your manager approves within 5 working days."
Chunk 3: "Employees get 10 paid sick days per year. A doctor's note is needed after 3 days."
```
Sentences stay whole. But chunk 2 still doesn't say it's about *parental* leave.

- **Pros:** respects paragraphs and sentences; works on almost any text; the default in LangChain/LlamaIndex (`RecursiveCharacterTextSplitter`).
- **Cons:** doesn't know about headings or meaning; chunks can still lose their context.
- **Use it for:** the general default when you don't have reliable structure.

#### 3. By heading (structure-aware) + heading-path metadata

**How it works**
1. Parse the document structure (markdown `#` headings, HTML `<h1>-<h3>`, PDF headings from a layout parser).
2. Make each section (heading + its text) one chunk. If a section is too long, split it recursively *inside* that section.
3. Store the **heading path** (e.g. `Leave Policy > Parental Leave > How to apply`) as metadata, and usually also prepend it to the chunk text.

**Mini example:**
```
Chunk 1: "[Leave Policy > Parental Leave] Employees with six months of service are eligible
          for 16 weeks of paid parental leave. Leave can be split into two blocks."
Chunk 2: "[Leave Policy > Parental Leave > How to apply] Submit the request in the HR portal
          at least 30 days before the start date. Your manager approves within 5 working days."
Chunk 3: "[Leave Policy > Sick Leave] Employees get 10 paid sick days per year. ..."
```
Now chunk 2 contains "Parental Leave", so a question about applying for parental leave finds it.

- **Pros:** chunks match how humans organised the content; one topic per chunk; heading path fixes most "lost context" problems; enables filtering by section.
- **Cons:** needs a decent parser and consistent headings; sections vary wildly in size (some need splitting, some need merging).
- **Use it for:** manuals, policies, documentation sites, contracts, reports.

#### 4. Small-to-big (parent-document retrieval)

**How it works**
1. Create **two levels**: small "child" chunks (e.g. 100-200 tokens, or single sentences) and large "parent" chunks (the full section or page, e.g. 1,000-2,000 tokens).
2. Embed and search only the **children**, because small chunks give precise matches.
3. Each child stores its `parent_id`. After retrieval, swap each child for its **parent** (deduplicating if several children share one parent) and send the parents to the LLM (Large Language Model).

**Mini example:**
```
Parent P1 = the whole "Parental Leave" section (eligibility + how to apply)
  Child C1: "Employees with six months of service are eligible for 16 weeks of paid parental leave."
  Child C2: "Leave can be split into two blocks."
  Child C3: "Submit the request in the HR portal at least 30 days before the start date."
  Child C4: "Your manager approves within 5 working days."
```
Question: "Am I eligible for parental leave and how do I apply?" → C1 matches best → the LLM receives **P1**, which includes the 30-day deadline from C3.

A variant, **sentence-window retrieval**, keeps one sentence per child and sends the sentence plus N sentences on either side.

- **Pros:** precise search *and* full context for the answer; directly fixes the chunk boundary problem.
- **Cons:** more tokens per answer (cost, lost-in-the-middle); two levels to store and keep in sync.
- **Use it for:** whenever answers need surrounding context (procedures, policies, legal).

#### 5. Contextual retrieval

**How it works** (introduced by Anthropic, 2024)
1. Chunk normally (e.g. recursive or by heading).
2. For each chunk, call an LLM with the **whole document plus the chunk**, asking: "Write 1-2 sentences that situate this chunk within the document, to improve search retrieval."
3. Prepend that sentence to the chunk, then embed it **and** add it to the BM25 (Best Matching 25) index.
4. To keep cost down, use prompt caching: the whole document is the cached prefix, and only the chunk changes per call.

**Mini example:**
```
Original chunk: "Submit the request in the HR portal at least 30 days before the start date."
Generated context: "This chunk is from ACME's 2026 Leave Policy and explains how employees
                    apply for parental leave."
Indexed text: "This chunk is from ACME's 2026 Leave Policy and explains how employees apply for
               parental leave. Submit the request in the HR portal at least 30 days before..."
```

- **Pros:** big measured improvement (Anthropic reported ~35% fewer retrieval failures with contextual embeddings, ~49% adding contextual BM25, ~67% with a reranker on top); works with any chunking method; fixes pronouns and missing subjects ("It expires after 90 days").
- **Cons:** one LLM call per chunk at ingestion (cheap with caching, but not free); re-run when documents change; the generated context can occasionally be wrong.
- **Use it for:** when evals show retrieval misses because chunks don't make sense on their own.

#### 6. Semantic chunking (bonus)

**How it works**
1. Split the text into sentences.
2. Embed each sentence.
3. Compare each sentence with the next. Where similarity drops sharply (a topic change), start a new chunk.

**Mini example:** the similarity between "...split into two blocks." and "Submit the request..." is fairly high (same topic) → same chunk. Between "...within 5 working days." and "Employees get 10 paid sick days..." it drops → new chunk.

- **Pros:** finds topic changes in text without headings.
- **Cons:** one embedding call per sentence at ingestion; results can be erratic; often no better than recursive chunking on structured docs.
- **Use it for:** long, flowing text without headings (transcripts, essays).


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
| Charts and images | "Revenue grew" only shown in a chart | Vision model writes a caption/description and you index that; or retrieve page images (ColPali (ColBERT-style retrieval with PaliGemma)) |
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
- **"What metadata do you store per chunk?"** doc_id, source URL/page, heading path, chunk index (for neighbours), created/updated date, version, ACL (Access Control List) groups, language, doc type.
- **"How do you handle a 300-page PDF?"** Structure-aware parse, chunk by section with heading paths, a summary per section or document for coarse retrieval (or a PageIndex-style tree), then fine retrieval within.

### Extraction terms explained

*Tables, spreadsheets, charts, slides and scans get their own full treatment in chapters 4 and 5.*

**Layout-aware parser (Unstructured, Docling, LlamaParse, Azure Document Intelligence).**
*How:* instead of reading the PDF's raw text stream, it detects page elements (title, paragraph, table, list, header/footer, figure) using layout models, then outputs them in reading order with their type.
*Example:* a two-column page with a pricing table → output: `Title: Pricing`, `Paragraph: ...`, `Table: | Plan | Price | ...` in the right order, footer removed.
*Pros:* tables and columns survive. *Cons:* slower and sometimes paid; still makes mistakes on unusual layouts.

**OCR (Optical Character Recognition).**
*How:* an image model reads pixels and outputs text with positions. Needed when a PDF is just scanned images.
*Example:* a scanned signed contract → text you can search. *Cons:* errors on poor scans and handwriting; loses layout unless combined with layout detection.

**Vision-LLM captions for charts.**
*How:* send the page or chart image to a vision model: "Describe this chart's data and key takeaway." Index the description as a chunk linked to the page.
*Example:* a bar chart becomes "Revenue grew from $2.1B (2024) to $2.6B (2025), driven by Cloud."

**ColPali (retrieve page images directly).**
*How:* skip text extraction; embed each page *image* into many small patch vectors and match query tokens against them (late interaction, see chapters 5 and 13). The LLM then reads the retrieved page image.
*Pros:* handles charts, slides, scans. *Cons:* bigger index; needs a vision-capable LLM.

**Dedup with hashing / MinHash.**
*How:* exact duplicates: hash the text (SHA-256) and drop repeats. Near-duplicates: MinHash turns each chunk into a small signature of shingles (word n-grams); two chunks with similar signatures are ~X% identical, and you keep one.
*Example:* the same disclaimer paragraph in 400 PDFs is indexed once.

<p class="nav">← Previous: <a href="01-rag-in-one-page.md">1. RAG in One Page</a> &nbsp;|&nbsp; Next: <a href="03-embeddings-and-vector-dbs.md">3. Embeddings and Vector Databases</a> →</p>

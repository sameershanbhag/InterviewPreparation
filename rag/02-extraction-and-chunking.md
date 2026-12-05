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


<p class="nav">← Previous: <a href="01-rag-in-one-page.md">1. RAG in One Page</a> &nbsp;|&nbsp; Next: <a href="03-embeddings-and-vector-dbs.md">3. Embeddings and Vector Databases</a> →</p>

# 5. Charts, Images, Slides and Scans (Multimodal RAG)

<p class="crumb">RAG: From Basics to Production · Part 2: Business Documents · Chapter 5 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** VLM (Vision-Language Model), ColPali (ColBERT + PaliGemma) / page-image retrieval, Multimodal embeddings.
>
> **Recap from earlier chapters:** [RAG (Retrieval-Augmented Generation)](01-rag-in-one-page.md) (ch. 1) · [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [OCR (Optical Character Recognition)](02-extraction-and-chunking.md) (ch. 2) · [Embedding](03-embeddings-and-vector-dbs.md) (ch. 3) · [Vector database](03-embeddings-and-vector-dbs.md) (ch. 3) · [Text-to-SQL](04-tables-and-spreadsheets.md) (ch. 4)
>
> **Used here before its own chapter (quick explainer):**
> - **IVF (Inverted File index)**, explained fully in [ch. 6](06-ivf-clustering.md): an index that groups vectors into clusters and only searches the closest few clusters ("read the aisle signs").
> - **BM25 (Best Matching 25)**, explained fully in [ch. 8](08-bm25-keyword-search.md): classic keyword search scoring: ranks chunks containing the query's words, weighting rare words most. Searching "error 5041" ranks chunks that literally contain "5041" first.
> - **Hybrid search**, explained fully in [ch. 9](09-hybrid-search-rrf.md): run keyword (BM25) and vector search side by side and merge the results.
> - **RRF (Reciprocal Rank Fusion)**, explained fully in [ch. 9](09-hybrid-search-rrf.md): merge ranked lists by position, not score: each item earns 1/(60 + rank) from every list.
> - **Reranking**, explained fully in [ch. 12](12-reranking.md): a second pass that re-scores the top ~50 results with a cross-encoder and keeps the best ~5.
> - **ColBERT (Contextualized Late interaction over BERT)**, explained fully in [ch. 13](13-colbert-late-interaction.md): one vector per token; each query word finds its best-matching document word and the scores are summed.
> - **Recall@k**, explained fully in [ch. 15](15-rag-evaluation.md): out of all test questions, the share where at least one correct chunk appears in the top k results ("@k" = "looking at the top k"). Example: 100 questions, the right chunk is in the top 5 for 82 of them → Recall@5 = 0.82. It matters because the LLM can only use what you retrieve. Also called hit rate@k.
> - **Golden set**, explained fully in [ch. 15](15-rag-evaluation.md): a fixed set of test questions with known correct sources/answers, used to score every change.
<!-- /terms -->



**Concept.** Business documents are full of things that aren't text: charts in reports, diagrams, slide decks, screenshots, scanned forms. There are three ways to make them retrievable: **(A) convert them to text**, **(B) embed images directly with a multimodal embedding model**, or **(C) treat every page as an image** (ColPali-style). At answer time you can also **send the image itself to a vision LLM (Large Language Model)**.

<!-- why -->
**ColPali** (ColBERT-style retrieval with PaliGemma) = ColBERT-style late interaction + **PaliGemma**, Google's vision-language model. **ColQwen** (ColBERT-style retrieval with Qwen2-VL) = the same idea on Alibaba's **Qwen2-VL**. **VLM** = Vision-Language Model. **OCR** = Optical Character Recognition.


![](diagrams/multimodal_options.png)

**Simple example.** A sales deck has a slide with only a bar chart titled "Pipeline by stage" and no other text. A text-only pipeline extracts "Pipeline by stage" and nothing else, so "How much pipeline is in negotiation?" can't be answered. Caption the chart, embed the slide image, or retrieve the page image and let a vision model read the bar values.

> **Say it:** "For visual business documents I'd parse text and tables structurally, caption charts with a vision model, and for visually heavy decks or scans use page-image retrieval like ColPali or a multimodal embedding, then pass the retrieved page images to a vision LLM to answer."

---

## Approach A: Convert visuals to text

### A1. Layout-aware parsing + OCR
**How it works**
1. Run a document parser that detects layout elements: titles, paragraphs, tables, figures, headers/footers (Docling, Unstructured, LlamaParse, Azure Document Intelligence, Reducto, Mistral OCR).
2. For scanned pages, OCR turns pixels into text; the parser keeps reading order and table structure.
3. Output clean markdown/HTML with element types; figures come out as image crops for the next step.

**Worked example.** A scanned invoice → `Vendor: ACME GmbH`, `Invoice #: 2026-0912`, a markdown table of line items, `Total: €4,310.00`.
- **Pros:** text pipelines, BM25 (Best Matching 25) and everything in this book keep working. **Cons:** charts and diagrams come out empty; OCR errors on bad scans.

### A2. Captioning images and charts with a vision LLM (VLM)
**How it works**
1. For every figure crop (or whole slide/page), call a vision LLM with a prompt like: *"Describe this figure for search. Include the title, chart type, axes, all data values you can read, and the main takeaway."*
2. Store the caption as a text chunk, linked to the image file and page number.
3. Embed + BM25-index the caption like any other chunk. Keep the image so you can show it or send it to the LLM at answer time.

**Worked example**
```
Image: bar chart "Pipeline by stage, Q4 2026"
Caption: "Bar chart titled 'Pipeline by stage, Q4 2026' showing sales pipeline value in $M by
stage: Prospecting 12.0, Qualification 8.5, Proposal 6.2, Negotiation 4.1, Closed won 2.3.
The pipeline narrows steadily; Negotiation holds $4.1M."
```
"How much pipeline is in negotiation?" → matches the caption → "$4.1M (slide 7)".

- **Pros:** works with any text retriever; captions are searchable by BM25 too; cheap at query time.
- **Cons:** one VLM call per image at ingestion; the VLM can misread values or skip details that later matter; diagrams with complex relationships are hard to describe fully.
- **Tip:** ask for exact values *and* the takeaway, and include surrounding text (slide title, paragraph before the figure) in the prompt for context.

### A3. Slides: one slide per chunk
**How it works**
1. Extract each slide's **title**, body text, **speaker notes**, and table content (python-pptx, or the parser).
2. Caption any charts/images on the slide (A2).
3. Build **one chunk per slide**: `Deck title > Slide N: Title` + bullet text + notes + captions. Store the slide image too.

**Worked example**
```
[Q4 Sales Review > Slide 7: Pipeline health]
Bullets: Pipeline down 8% vs Q3; Negotiation stage stalled.
Speaker notes: Two large EMEA deals slipped to Q1.
Chart: Pipeline by stage, Q4 2026 - Prospecting 12.0, ..., Negotiation 4.1 ($M).
```
- **Why per slide:** a slide is a self-contained unit of meaning; splitting it loses context, and merging slides mixes topics. Speaker notes often hold the real explanation.
- **Cons:** sparse slides (a title + an image) depend entirely on good captions or page-image retrieval.

---

## Approach B: Multimodal embeddings (image and text in one vector space)

**How it works**
1. A multimodal embedding model maps **images and text into the same vector space**, so a text query lands near matching images.
2. Embed each image, slide screenshot or page (some models also accept interleaved text + image as one input).
3. Embed the user's text question with the same model and search as usual.

**Models (check current versions):** CLIP (Contrastive Language-Image Pre-training) / SigLIP (Sigmoid Loss for Language-Image Pre-training) (open source, good for natural photos, weak on text-heavy documents), **Cohere Embed v4** (text, images and mixed inputs, up to 128k context, Matryoshka dimensions 256-1,536), **Voyage multimodal** models, Jina and Nomic multimodal embeddings, and open VLM-based embedders.

**Worked example.** Query "org chart of the finance team" → the embedding lands near the slide image of the finance org chart, even though the slide's only text is people's names.

- **Pros:** no captioning step; captures visual layout and content; one index for text and images.
- **Cons:** one vector per page/image is coarse (a dense page squeezed into one vector); weaker than ColPali-style models on text-heavy pages; exact numbers inside charts aren't reliably captured; no BM25 for exact codes unless you also extract text.
- **Use when:** image-heavy content (product photos, diagrams, slides) where captions would be expensive or lossy.

---

## Approach C: Page-as-image retrieval (ColPali / ColQwen)

**How it works**
1. Render every page (PDF page or slide) as an image. **No OCR, no parsing, no chunking.**
2. A vision-language model splits the page into small **patches** (e.g. ~1,000 per page) and produces **one vector per patch**.
3. The query is embedded into one vector per **token**.
4. Score = **late interaction (MaxSim)**: each query token finds its best-matching patch, and the scores are summed (same idea as ColBERT (Contextualized Late interaction over BERT), chapter 13).
5. Return the top pages as images.

**Worked example.** Query "EMEA revenue growth Q3" → the token "EMEA" matches the patch containing the "EMEA" row label in a table image, and "growth" matches the "QoQ growth" column header patch → that page ranks top, even though nothing was ever OCR'd.

- **Models:** ColPali (built on PaliGemma), **ColQwen2 / ColQwen2.5** (Qwen2-VL based, generally stronger), and newer successors; benchmarked on **ViDoRe** (Visual Document Retrieval benchmark) (visual document retrieval). Byaldi and Vespa/Qdrant multi-vector support make them easy to try.
- **Pros:** handles charts, tables, layouts, handwriting and scans with one pipeline; often beats parse-then-embed on visually rich documents; much simpler ingestion.
- **Cons:** storage (hundreds to ~1,000 vectors per page; compression and pooling help); retrieval is per *page*, not per paragraph; needs GPU for indexing; the generator must be a **vision LLM** that reads the page image.

---

## Answer time: send the image to a vision LLM

**How it works.** After retrieving (via any approach), pass the **page or slide image** itself, optionally with extracted text, to a vision-capable LLM: *"Using these pages, answer the question and cite the page number."*

**Worked example.** Retrieved: slide 7 image. Question: "Which stage has the biggest drop-off?" The model reads the bars directly: "The biggest drop is Prospecting → Qualification, from $12.0M to $8.5M (−$3.5M), slide 7."

- **Pros:** the model sees exactly what a human sees; no caption loss.
- **Cons:** image tokens are expensive (a page can cost hundreds to a couple of thousand tokens); slower; limit to the top 3-5 pages.

---

## Decision table: what to use when

| Content | Best default | Add when needed |
|---|---|---|
| Text-heavy PDFs with some tables | A1 parser + tables (previous chapter) | A2 captions for the few figures |
| Reports with many charts | A1 + A2 captions | C page-image retrieval if captions miss details |
| Slide decks | A3 one chunk per slide (+ notes + captions) | C or B for image-only slides |
| Scanned forms, invoices | A1 OCR + field extraction | C if layouts vary wildly |
| Diagrams, org charts, product photos | B multimodal embeddings | A2 captions for BM25 and exact names |
| Visually dense mixed corpus, small team, accuracy first | C ColPali/ColQwen + vision LLM | Text hybrid in parallel for exact IDs |
| Spreadsheets / numeric questions | Text-to-SQL (previous chapter) | Not RAG (Retrieval-Augmented Generation) at all |

**Common production pattern (hybrid):** text pipeline (parse + captions + BM25 + dense) **and** a page-image index in parallel → fuse with RRF (Reciprocal Rank Fusion) → rerank → send top pages as text *and* images to a vision LLM.

## Going deeper

### Costs and numbers (rough, check current pricing)
| Step | Cost driver |
|---|---|
| Parsing | Per page; open-source tools (Docling, Unstructured OSS) run free on your hardware, APIs charge per page |
| VLM captioning | One vision call per figure or slide at ingestion; image input tokens dominate |
| Multimodal embedding | One call per image/page |
| ColPali/ColQwen | GPU indexing; storage of ~hundreds to ~1,000 patch vectors per page (compress/pool) |
| Answer with images | Image tokens per page in the prompt × pages × queries, the biggest *ongoing* cost |

### Failure modes and fixes
| Failure | Fix |
|---|---|
| Chart values misread in captions | Ask for exact values; spot-check; send the image at answer time for numeric questions |
| Image-only slide never retrieved | Caption it, or add page-image retrieval |
| Exact part numbers in images missed | OCR text + BM25 alongside image retrieval |
| Too many image tokens per answer | Rerank pages, send the top 2-3; crop to the relevant region |
| Context lost from surrounding text | Include slide title / nearby paragraph in captions and chunk metadata |
| Logos and decorative images clutter the index | Filter tiny or repeated images (hash) before captioning |
| Charts embedded as vector graphics, not images | Render the page to an image before captioning |

### Interviewer follow-ups
- **"Our company docs are mostly PowerPoints and Excel. How would you design RAG?"** Slides: one chunk per slide with title, bullets, notes and VLM captions, plus slide images for answer time (and page-image retrieval if many slides are visual). Excel: load into a database and use text-to-SQL; don't chunk spreadsheets. A router picks the path per question.
- **"Captioning or multimodal embeddings?"** Captions give text you can BM25-search and inspect, and work with any LLM; multimodal embeddings skip a costly step and capture visuals captions miss. Many teams do both and evaluate on their golden set.
- **"Why ColPali over OCR?"** OCR + parsing breaks on complex layouts, charts and scans, and it's a multi-step pipeline to maintain. ColPali indexes the page as seen and often retrieves better on visually rich documents. The trade-offs are storage, GPU indexing and needing a vision LLM to answer.
- **"How do you evaluate multimodal RAG?"** The same retrieval metrics (Recall@k on page IDs) with questions that specifically target charts, tables and image-only content, plus answer correctness on numeric questions.

### Terms explained
**VLM (vision-language model).** An LLM that accepts images as input and can describe or reason about them.
**Patch.** A small square region of an image (e.g. 14×14 or 28×28 pixels) that a vision model turns into one vector.
**ViDoRe.** A benchmark for retrieving the right document page from page images.
**Token pooling.** Merging similar patch vectors to cut ColPali's storage with little loss.
**python-pptx.** A Python library to read slide titles, text boxes, tables and speaker notes from .pptx files.

<p class="nav">← Previous: <a href="04-tables-and-spreadsheets.md">4. Tables and Spreadsheets in RAG</a> &nbsp;|&nbsp; Next: <a href="06-ivf-clustering.md">6. IVF: Clustering Index ("the Supermarket")</a> →</p>

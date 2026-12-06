# 4. Tables and Spreadsheets in RAG

<p class="crumb">RAG: From Basics to Production · Part 2: Business Documents · Chapter 4 of 19 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Multi-vector retriever, Text-to-SQL.
>
> **Recap from earlier chapters:** [RAG (Retrieval-Augmented Generation)](01-rag-in-one-page.md) (ch. 1) · [Chunk / chunking](02-extraction-and-chunking.md) (ch. 2) · [Embedding](03-embeddings-and-vector-dbs.md) (ch. 3) · [Vector database](03-embeddings-and-vector-dbs.md) (ch. 3)
>
> **Used here before its own chapter (quick explainer):**
> - **BM25 (Best Matching 25)**, explained fully in [ch. 8](08-bm25-keyword-search.md): classic keyword search scoring: ranks chunks containing the query's words, weighting rare words most. Searching "error 5041" ranks chunks that literally contain "5041" first.
> - **Golden set**, explained fully in [ch. 15](15-rag-evaluation.md): a fixed set of test questions with known correct sources/answers, used to score every change.
> - **Prompt injection** ([AI System Design ch. 8](../ai-system-design/08-prompt-injection.md)): untrusted text (a user, a web page, a document) that the model mistakes for instructions.
<!-- /terms -->



**Concept.** Business knowledge often lives in **tables**: pricing sheets, financial statements, KPI reports, Excel files. Plain text RAG (Retrieval-Augmented Generation) handles them badly. A table's meaning comes from its **rows × columns structure**, and naive extraction or chunking destroys it. There are four main strategies, and the right one depends on whether you need to *find* a table, *read* it, or *calculate* with it.

**Simple example.** "What's the price of the Pro plan for 50 seats in Europe?" The answer sits at the intersection of row "Pro", column "EU, 50 seats" in a pricing table. If the table was extracted as `Plan Basic Pro Enterprise Seats 10 50 ... EUR 9 25 ...`, no retriever and no LLM (Large Language Model) can reliably find the cell.

> **Say it:** "I treat tables as first-class objects: parse them structurally, retrieve them via a text summary, give the LLM the raw table, and route numeric or aggregate questions over real spreadsheets to SQL or pandas instead of RAG."

---

## The four strategies

Running example, a small table from a quarterly report:

| Region | Q2 2026 revenue ($M) | Q3 2026 revenue ($M) | QoQ growth |
|---|---|---|---|
| North America | 410 | 432 | 5.4% |
| EMEA | 220 | 260 | 18.2% |
| APAC | 150 | 158 | 5.3% |

### Strategy 1: Table → markdown (keep the table whole)

**How it works**
1. Parse the document with a layout-aware parser that detects tables (Docling, Unstructured, LlamaParse, Azure Document Intelligence, Reducto).
2. Convert each table to **markdown or HTML**. HTML can represent merged cells and multi-level headers; markdown is more compact.
3. Keep each table as **one chunk**, together with its caption and the sentence before it ("Table 3: Revenue by region"), plus the heading path as metadata.
4. If a table is too big for one chunk, split it by rows and **repeat the header row in every piece**.

**Worked example (chunk text):**
```
[Q3 2026 Report > Financial Results > Table 3: Revenue by region]
| Region | Q2 2026 revenue ($M) | Q3 2026 revenue ($M) | QoQ growth |
|---|---|---|---|
| North America | 410 | 432 | 5.4% |
| EMEA | 220 | 260 | 18.2% |
| APAC | 150 | 158 | 5.3% |
```

- **Pros:** simple; the LLM reads markdown tables well; structure preserved.
- **Cons:** embeddings of a grid of numbers are weak, because a vector of "| 410 | 432 | 5.4% |" doesn't capture "EMEA grew fastest". Retrieval by meaning is poor.
- **Use when:** small/medium tables inside documents, and as the *storage* format for every other strategy.

### Strategy 2: Summary + multi-vector retriever (search the summary, return the table)

![](diagrams/table_multivector.png)

**How it works**
1. Extract the table as in strategy 1 and give it an ID.
2. Ask an LLM to write a **natural-language summary** of the table: what it shows, the dimensions, the key takeaways and the notable values.
3. **Embed the summary** (and index it in BM25 (Best Matching 25)), storing `table_id` with it. The raw table is kept in a document store, not embedded.
4. At query time, search matches the summary; you then **fetch the raw table by ID** and give *that* to the LLM.

This pattern is called the **multi-vector retriever**: what you *search* (the summary) is different from what you *return* (the raw table).

**Worked example**
```
Summary (embedded): "Table 3 from the Q3 2026 quarterly report shows revenue by region for
Q2 and Q3 2026 in millions of dollars. EMEA had the highest quarter-over-quarter growth at
18.2% (220 to 260). North America is the largest region at 432. APAC grew 5.3%."
```
Question: "Which region grew fastest last quarter?" → matches the summary ("highest quarter-over-quarter growth") → the LLM receives the raw table and answers "EMEA, 18.2%" with the exact figures.

- **Pros:** retrieval by meaning works; the LLM still sees exact numbers, so it doesn't rely on the summary's paraphrase.
- **Cons:** one LLM call per table at ingestion; summaries can miss a detail someone later asks about (mitigate with several summaries or questions per table).
- **Variant:** generate 3-5 **hypothetical questions** each table answers ("Which region grew fastest in Q3 2026?") and embed those too.
- **Use when:** documents with many tables (financial reports, product specs), and the questions are about what tables *say*.

### Strategy 3: Row-level chunks with headers (each row becomes a sentence)

**How it works**
1. For each row, write a self-contained text using the column headers: `{Region}: Q2 revenue {x}, Q3 revenue {y}, growth {z}`.
2. Add table-level context (table title, document, date) to every row chunk.
3. Embed and BM25-index every row.

**Worked example (three chunks):**
```
"Q3 2026 Report, revenue by region. Region: EMEA. Q2 2026 revenue: $220M. Q3 2026 revenue: $260M. QoQ growth: 18.2%."
"Q3 2026 Report, revenue by region. Region: North America. Q2 2026 revenue: $410M. Q3 2026 revenue: $432M. QoQ growth: 5.4%."
"Q3 2026 Report, revenue by region. Region: APAC. ..."
```
Question: "What was EMEA's revenue in Q3?" → the EMEA row matches precisely (BM25 on "EMEA", embedding on "revenue").

- **Pros:** precise lookups of a specific entity; works great for catalogs, price lists, directories, product specs.
- **Cons:** loses cross-row comparisons ("which is highest?" needs all rows); many chunks for big tables.
- **Use when:** "look up the row for X" questions over catalog-style tables (products, SKUs, employees, locations).

### Strategy 4: Text-to-SQL or pandas over real tabular data

![](diagrams/tabular_router.png)

**How it works**
1. Load spreadsheets and CSVs into a **real database** (Postgres, DuckDB, SQLite) or pandas dataframes. Don't chunk them.
2. Give the LLM the **schema**: table names, columns, types, a few sample rows, and descriptions of what columns mean.
3. The LLM writes a SQL query (or pandas code) for the question.
4. Execute it in a **sandbox with read-only permissions**, then have the LLM explain the result.
5. A **router** decides per question: document RAG, SQL, or both.

**Worked example**
Question: "What was total revenue across all regions in Q3, and which region grew fastest?"
```sql
SELECT SUM(q3_revenue) AS total_q3,
       (SELECT region FROM revenue_by_region ORDER BY qoq_growth DESC LIMIT 1) AS fastest
FROM revenue_by_region;
-- total_q3 = 850, fastest = EMEA
```
Answer: "Total Q3 revenue was $850M; EMEA grew fastest at 18.2%."

- **Pros:** exact arithmetic (LLMs are bad at adding 500 numbers in their head); handles aggregates, filters, joins, millions of rows.
- **Cons:** wrong SQL gives confidently wrong answers; needs clean schemas and column descriptions; security (read-only, row-level permissions, query timeouts).
- **Use when:** the data is genuinely tabular (Excel exports, CRM, finance systems) and questions involve **counting, summing, filtering, ranking or trends**.

---

## Decision table: which table strategy?

| Your data / question | Strategy |
|---|---|
| A few tables inside reports, questions about what they say | 1 (markdown) + 2 (summary retrieval) |
| Many tables, need to find the right one | 2, multi-vector with summaries or hypothetical questions |
| Catalog / price list, "what's the X for item Y?" | 3, row-level chunks (plus BM25 for IDs) |
| Spreadsheets, CRM exports; totals, averages, rankings, trends | 4, text-to-SQL / pandas |
| "Why did EMEA grow?" (numbers + explanation) | Router: SQL for the numbers + RAG for commentary in the report text |

---

## Going deeper

### Failure modes and fixes

| Failure | Example | Fix |
|---|---|---|
| Merged cells / multi-level headers flattened | "2026 → Q2, Q3" header becomes two meaningless columns | HTML output keeps colspan/rowspan; or flatten headers into "2026 Q2" |
| Table split across pages | Second half has no header | Parsers that merge cross-page tables; repeat headers when splitting |
| Units lost | "Revenue (in $M)" only in caption | Put the caption and units in the chunk and in the summary |
| LLM does arithmetic wrong | Sums 40 rows from a markdown table | Route calculations to SQL/pandas or a code tool |
| Text-to-SQL picks the wrong column | "revenue" vs "net_revenue" vs "gross_revenue" | Column descriptions, example queries (few-shot), a semantic layer / metrics definitions |
| SQL injection or runaway queries | "drop table" or a full scan of 1B rows | Read-only user, allowlisted tables, query timeouts and row limits |
| Excel quirks | Several tables on one sheet, notes in cells, hidden rows | Detect table regions per sheet; clean before loading; keep sheet name as metadata |

### Numbers and costs
- Summarising a table: one LLM call (~500-2,000 tokens in) per table at ingestion. 10,000 tables is a modest one-off cost with a small model.
- Text-to-SQL: one LLM call to write the query + execution (ms to seconds) + one call to explain. Accuracy on real enterprise schemas is far below benchmark numbers unless you add column descriptions and examples.

### Interviewer follow-ups
- **"Why not just embed the markdown table?"** Embeddings of number grids carry little meaning, so similarity search misses them. Embed a summary or hypothetical questions, and return the raw table.
- **"How do you answer 'total sales by region last year' from 200 Excel files?"** Don't RAG it. Ingest the files into a warehouse table with a consistent schema, then text-to-SQL with column descriptions, read-only execution, and show the query to the user for transparency.
- **"How do you know text-to-SQL is right?"** A golden set of question → expected SQL result; check results match (not query text); show the SQL in the UI; restrict to well-documented views.
- **"A question needs both a number and an explanation."** Route to both: SQL for the figure, RAG for the narrative. The LLM composes the answer and cites both.

### Terms explained

**Multi-vector retriever.** Store several representations per item: one or more for *searching* (summary, hypothetical questions, row sentences) and one for *answering* (the raw table). Search vectors point back to the item ID. LangChain's `MultiVectorRetriever` is a well-known implementation.

**Semantic layer.** A curated definition of business metrics ("revenue = sum(amount) where status = 'paid'") that the LLM queries instead of raw tables, so "revenue" always means the same thing.

**DuckDB.** An in-process analytical database that can query CSV, Parquet and Excel-exported files directly with SQL. Handy for letting an LLM query spreadsheets without a server.

<p class="nav">← Previous: <a href="03-embeddings-and-vector-dbs.md">3. Embeddings and Vector Databases</a> &nbsp;|&nbsp; Next: <a href="05-charts-images-slides-scans.md">5. Charts, Images, Slides and Scans (Multimodal RAG)</a> →</p>

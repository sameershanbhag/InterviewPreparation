# Interview Preparation

System design study notes, one system at a time. Each system is its own folder and reads like a short book: start at the folder's README, then follow the chapters in order. Every chapter starts with a one-page core (the concept, a simple example, a diagram, and a line to say in the interview), then a **Going deeper** section with failure modes and fixes, interviewer follow-ups with strong answers, numbers and defaults, and production gotchas.

## Systems

| # | System | Chapters | Start here |
|---|---|---|---|
| 1 | **RAG: From Basics to Production** | 19 | [rag/](rag/README.md) |
| 2 | **AI System Design: Patterns for Production** | 12 | [ai-system-design/](ai-system-design/README.md) |

**Night before the interview:** [cheat-sheet.md](cheat-sheet.md)

**Acronym glossary:** [glossary.md](glossary.md) (full forms of HNSW, BM25, RRF, ColBERT and 50+ more)

**Suggested path:** AI System Design chapter 1 (the framework) → the RAG book → the rest of AI System Design.

## Adding a new system

Create a new top-level folder (for example `url-shortener/`) with a `README.md` index, numbered chapter files (`01-...md`, `02-...md`), and a `diagrams/` folder. Then add a row to the table above.

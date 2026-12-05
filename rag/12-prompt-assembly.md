# 12. Prompt Assembly (after retrieval)

<p class="crumb">RAG: From Basics to Production · Part 4: Generating the Answer · Chapter 12 of 17 · <a href="README.md">Index</a></p>

**1. Delimiters + metadata.** Chunk 1 says the refund window is 30 days; an older chunk says 14. Concatenated, they read as one contradiction. With labels, the model sees two sources and resolves by date.
```
<doc id="1" source="refund-policy" updated="2026-03">...30 days...</doc>
<doc id="3" source="refund-policy-v1" updated="2023-01">...14 days...</doc>
```

**2. "Answer only from context."** Without it, the model fills gaps (e.g. international returns) from general knowledge: confident and unsourced. Explicitly allow "I don't know". Clamp hard for medical/legal, looser for internal docs.

**3. Lost in the middle.** Models attend most to the start and end. Put the best chunk first and the second best last.

![](diagrams/lost_middle.png)

2026 status: milder on frontier models (~5-15 point drop) but real; longer context hurts more (15-30% loss from 4k to 128k). **4-8 good chunks beat 20 mediocre ones.**

**4. Citations.** A marker per claim gives an audit trail and reduces invention.

> **Say it:** "Labelled chunks, a grounding rule that permits 'I don't know', best chunks at the edges, and per-claim citations."


<p class="nav">← Previous: <a href="11-colbert-late-interaction.md">11. ColBERT: Late Interaction</a> &nbsp;|&nbsp; Next: <a href="13-rag-evaluation.md">13. RAG Evaluation</a> →</p>

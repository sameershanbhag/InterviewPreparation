# 1. AI System Design Framework

<p class="crumb">AI System Design: Patterns for Production · Part 1: The Framework · Chapter 1 of 12 · <a href="README.md">Index</a></p>

**Concept.** An 8-step checklist to structure any "design an AI system" answer, so you don't jump straight to "I'd use GPT and Pinecone".

![](diagrams/framework.png)

**Simple example.** "Design an HR question bot." Don't start with the model. Start with: who asks, how many a day, how fresh must answers be, and can every employee see every document?

**The 8 steps**
1. **Clarify:** users, scale (QPS, corpus size), latency, cost of a wrong answer, freshness, access control.
2. **Data:** sources, extraction, chunking, permissions.
3. **Retrieval:** hybrid search, reranking, query rewriting.
4. **Model:** which model, routing, prompting vs fine-tuning.
5. **Serving:** latency and cost (caching, speculative decoding).
6. **Reliability:** backpressure, bulkheads, fallbacks.
7. **Safety:** prompt injection, privacy, guardrails.
8. **Eval and rollout:** golden set, online metrics, canary.

**45-minute pacing:** 5 min clarify, 5 min high-level diagram, 20 min deep dive (usually retrieval + eval), 10 min scale/safety/cost, 5 min trade-offs.

> **Say it:** "I'll pin down scale, latency, risk, freshness and access control first, then split the design into an offline ingestion pipeline and an online query pipeline."


<p class="nav">Next: <a href="02-prefix-caching.md">2. Prefix Caching</a> →</p>

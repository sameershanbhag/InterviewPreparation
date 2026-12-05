# 9. Differential Privacy

<p class="crumb">AI System Design: Patterns for Production · Part 4: Safety and Privacy · Chapter 9 of 12 · <a href="README.md">Index</a></p>

**Concept.** A guarantee that the output (a statistic or a trained model) barely changes whether or not **any one person's** data was included, so no one can tell if you were in the data.

![](diagrams/dp.png)

**Simple example.** A model fine-tuned on support tickets could recite *"Alice's card ending 4421 was charged twice."* With DP training it learns "double charges happen after retries" but can't reproduce Alice's ticket.

**How it works**
- **ε (epsilon)** = privacy budget. Smaller means more noise, more privacy, less accuracy.
- **DP-SGD:** clip each example's gradient, add noise, track ε (Opacus).
- Used by Apple, Google and the US Census.
- For RAG the bigger risk is retrieving docs the user can't see, so use ACL filters too.

> **Say it:** "If we fine-tune on user data I'd redact PII and use DP-SGD so the model can't memorize records. For RAG, ACL filtering happens in the retriever."


<p class="nav">← Previous: <a href="08-prompt-injection.md">8. The 4 Types of Prompt Injection</a> &nbsp;|&nbsp; Next: <a href="10-calibration.md">10. The Calibration Problem</a> →</p>

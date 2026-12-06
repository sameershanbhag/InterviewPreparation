# 11. Conformal Prediction

<p class="crumb">AI System Design: Patterns for Production · Part 5: Trust and Rollout · Chapter 11 of 12 · <a href="README.md">Index</a></p>

<!-- terms -->
> **Terms you'll meet in this chapter**
>
> **New here:** Conformal prediction, Coverage.
>
> **Recap from earlier chapters:** [Calibration](10-calibration.md) (ch. 10)
>
> **Used here before its own chapter (quick explainer):**
> - **Canary rollout**, explained fully in [ch. 12](12-canary-deployments-for-prompts.md): ship a change to a small slice of traffic first, compare metrics, then expand or roll back.
<!-- /terms -->



**Concept.** Wrap any model so it outputs a **set** of answers with a guarantee: "the true answer is in this set 90% of the time."

![](diagrams/conformal.png)

**Simple example.** A 20-category ticket classifier. Easy ticket: set = {billing}, so auto-route it. Ambiguous ticket: set = {billing, refund, account}, so send it to a human. **The set size is an honest uncertainty signal.**

**How it works**
1. Hold out ~500 labelled examples (the calibration set).
2. Score how wrong the model was on each (e.g. 1 − probability of the true label).
3. Take the 90th-percentile score as the threshold.
4. For new inputs, return every label under the threshold.

- Works with any model. Breaks under **distribution shift**, so recalibrate.

> **Say it:** "To decide answer vs escalate, I'd use conformal prediction: single-label sets get automated, bigger sets go to a human."



<!-- deep -->

## Going deeper

### Worked numbers
Calibration set of 500 tickets. Score = 1 − p(true label). The 90th-percentile score is **q = 0.60**, meaning that in 90% of calibration cases the model gave the true label at least 0.40 probability. So for a new ticket, include every label with **p ≥ 0.40**:
- Ticket A: billing 0.80, refund 0.15 → set = **{billing}** → automate.
- Ticket B: billing 0.45, refund 0.42, account 0.10 → set = **{billing, refund}** → human.
- Ticket C: nothing above 0.40 → empty set → definitely a human (the model is lost).

### Where it's used with LLMs
- Deciding when to answer vs abstain, with a guaranteed error rate on answered questions.
- Returning a set of candidate documents with guaranteed recall.
- Multiple-choice and classification with LLMs (use token probabilities as scores).

### Failure modes
| Failure | Fix |
|---|---|
| Coverage breaks in production | Distribution shift; recalibrate on recent data, monitor coverage |
| Sets too large to be useful | Better underlying model; the set size honestly reflects uncertainty |
| Guarantee is marginal (on average), not per group | Use group-conditional (Mondrian) conformal for important subgroups |

### Interviewer follow-ups
- **"Calibration or conformal?"** Calibration makes confidence numbers honest; conformal gives a coverage guarantee on top. Use conformal when you need a guaranteed error rate for automation decisions.

### Terms explained

**Non-conformity score.** A number saying how "strange" a label is for an input according to the model. Common choice: 1 − probability the model assigned to that label. High = the model thinks the label is unlikely.

**Exchangeability.** The assumption that calibration data and future data come from the same distribution, so the order doesn't matter. If production traffic changes (new product, new language), the guarantee weakens.

**APS (Adaptive Prediction Sets).** Instead of a fixed probability cutoff, sort labels by probability and add them until their cumulative probability passes a calibrated threshold. Gives smaller sets for easy inputs and larger ones for hard inputs.

**Coverage.** The fraction of times the true answer is inside the set. Target 90% → in production, measure it on labelled samples; if it falls to 80%, recalibrate.

<p class="nav">← Previous: <a href="10-calibration.md">10. The Calibration Problem</a> &nbsp;|&nbsp; Next: <a href="12-canary-deployments-for-prompts.md">12. Canary Deployments for Prompts</a> →</p>

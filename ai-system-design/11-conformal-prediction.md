# 11. Conformal Prediction

<p class="crumb">AI System Design: Patterns for Production · Part 5: Trust and Rollout · Chapter 11 of 12 · <a href="README.md">Index</a></p>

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


<p class="nav">← Previous: <a href="10-calibration.md">10. The Calibration Problem</a> &nbsp;|&nbsp; Next: <a href="12-canary-deployments-for-prompts.md">12. Canary Deployments for Prompts</a> →</p>

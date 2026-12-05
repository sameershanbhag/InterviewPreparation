# 10. The Calibration Problem

<p class="crumb">AI System Design: Patterns for Production · Part 5: Trust and Rollout · Chapter 10 of 12 · <a href="README.md">Index</a></p>

**Concept.** A model is calibrated when its **confidence matches its accuracy**: "90% sure" should be right 90% of the time. LLMs are often **overconfident**.

**Simple example.** A ticket classifier claims 90%+ confidence on 1,000 tickets but only 700 are right. Auto-routing everything above 90% sends 30% of those tickets to the wrong team.

**How it works**
- Measure with a **reliability diagram** (confidence bucket vs actual accuracy) and **ECE** (the average gap).
- Fix classifiers with **temperature scaling** on a held-out set.
- For LLMs, "I'm 90% sure" in words is unreliable. Better signals: log-probs, **self-consistency** (ask 5 times and check agreement), a verifier model.
- Any "auto-approve above X" rule is only as good as the calibration behind X.

> **Say it:** "Raw confidence isn't trustworthy for routing, so I'd calibrate on held-out data before setting auto-approve vs human-review thresholds."


<p class="nav">← Previous: <a href="09-differential-privacy.md">9. Differential Privacy</a> &nbsp;|&nbsp; Next: <a href="11-conformal-prediction.md">11. Conformal Prediction</a> →</p>

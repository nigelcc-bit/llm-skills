# Agent Quality

Skills for checking whether an LLM or agent output can be trusted.

## Reasoning reliability

Two skills built on "Thinking Past the Answer" (Caldarella et al., 2026): long reasoning can reach the right answer and then reason its way out of it, and shortening the reasoning does not fix that. The house format is bundled as references/output-format.md.

| Skill | What it answers | Method source | Works in |
| --- | --- | --- | --- |
| [flip-check](flip-check.skill) | Did this analysis change its verdict, and was each change earned by new evidence? | Prefix-level trajectory evaluation, failure taxonomy (Caldarella et al. 2026) | Chat (makes Claude Code prompt for the exact protocol) |
| [overthink-study](overthink-study.skill) | Does more reasoning make an LLM's market calls worse? | Reasoning sufficiency, harmful vs verbose overthinking, robustness checks (Caldarella et al. 2026) | Chat (makes Claude Code prompt) |

## How they connect
- **Start with** flip-check on any long analysis or agent log.
- **Then** overthink-study to measure the effect properly across many events.
- **Test it:** small-sample-truth on flip and accuracy rates.
- **Not for:** judging whether a final call is right (use the research skills for that).

## How to use each skill

### flip-check (Chat)
- **Give it:** the reasoning text in order, what the verdict is, and the source material; the true outcome if known.
- **Data:** none beyond the text. The exact protocol needs a model you can re-run.
- **Example:** "flip-check this trading agent log, verdict is long / short / no trade, the trade closed at a loss."

### overthink-study (Chat, makes Claude Code prompt)
- **Give it:** models and reasoning settings, each model's training cutoff, the question family.
- **Data:** federalreserve.gov, BLS, FRED, filings for outcomes; licensed consensus stays out of public repos.
- **Example:** "/overthink-study: does high reasoning effort hurt FOMC decision calls versus low effort?"

## Agent evolution

Two skills for improving a skill, prompt, bot persona or agent harness without fooling yourself. They follow the regularised, noise-aware acceptance logic in "Reasoning-Regularised Self-Improvement" (Xia et al., 2026) and general overfitting practice.

| Skill | What it answers | Method source | Works in |
| --- | --- | --- | --- |
| [harness-audit](harness-audit.skill) | Is this skill, prompt or persona overfit to one grader, task type or genre, and which blocks should be kept, rewritten or pruned? | Overfitting audit by block; Goodhart's law | Chat |
| [evolve-gate](evolve-gate.skill) | Should I keep this edit? Leak critic, noise floor, cost gate and a stricter rule when the gain is inside the noise. | Regularised acceptance gates (Xia et al. 2026); shrinkage (Hastie et al. 2009) | Chat (makes Claude Code prompt for the noise runs) |

## How they connect (evolution)
- **Start with** harness-audit before any improvement loop, so you are not optimising an overfit base.
- **Then** run each edit through evolve-gate, which keeps a ledger line per round.
- **Not for:** judging whether a final market call is right.

### harness-audit (Chat)
- **Give it:** the full text of the skill, prompt or persona, and what it is evaluated on if known.
- **Data:** none beyond the text. It labels every block keep, rewrite or prune. The 10% length threshold for grader echo and genre lock is a starting guess, not a result from the paper.
- **Example:** "Harness-audit this bot persona. It works in one channel but not others."

### evolve-gate (Chat, makes Claude Code prompt)
- **Give it:** the old and new versions, their scores, token cost per run, and the noise-run results if you have them.
- **Data:** it needs N >= 10 runs of the unchanged version to set the noise floor. If the cost coefficient has not been calibrated, the verdict is marked provisional.
- **Example:** "v2 scored 0.04 higher than v1 and costs 20% more tokens. Evolve-gate it."

## Sources

Papers:
- Caldarella, S., Talon, D., Aljundi, R., Ricci, E. and Mancini, M. (2026). Thinking Past the Answer: Evaluating Harmful Overthinking in Large Reasoning Models. arXiv:2606.02835.
- Chen, X. et al. (2025). Do NOT Think That Much for 2+3=? On the Overthinking of o1-like LLMs. ICML.
- Muennighoff, N. et al. (2025). s1: Simple test-time scaling. EMNLP.
- McNemar, Q. (1947). Note on the sampling error of the difference between correlated proportions or percentages. Psychometrika.
- Xia et al. (2026). Reasoning-Regularised Self-Improvement. arXiv:2609.24972.
- Hastie, T., Tibshirani, R. and Friedman, J. (2009). The Elements of Statistical Learning, 2nd ed., Ch. 3.
- Goodhart, C. (1975). Problems of monetary management: the U.K. experience.

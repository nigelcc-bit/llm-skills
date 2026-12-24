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

Three skills for improving a skill, prompt, bot persona or agent harness without fooling yourself. They follow the regularised, noise-aware acceptance logic in "RRSI: Regularized Recursive Self-Improvement of Agent Harnesses" (Xia et al., 2026) and general overfitting practice.

| Skill | What it answers | Method source | Works in |
| --- | --- | --- | --- |
| [harness-audit](harness-audit.skill) | Is this skill, prompt or persona overfit to one grader, task type or genre, and which blocks should be kept, rewritten or pruned? | Overfitting audit by block; Goodhart's law | Chat |
| [evolve-gate](evolve-gate.skill) | Should I keep this edit? Leak critic, noise floor, cost gate and a stricter rule when the gain is inside the noise. | Regularised acceptance gates (Xia et al. 2026); shrinkage (Hastie et al. 2009) | Chat (makes Claude Code prompt for the noise runs) |
| [lesson-distill](lesson-distill.skill) | What one lesson should the next run take from this run? **Untested.** | Idea from ReasoningBank (Ouyang et al. 2026) | Chat |

## How they connect (evolution)
- **Start with** harness-audit before any improvement loop, so you are not optimising an overfit base.
- **Then** run each edit through evolve-gate, which keeps a ledger line per round.
- **After a run with a clear outcome,** lesson-distill proposes one lesson. Treat it as an edit and gate it like any other.
- **Not for:** judging whether a final market call is right.

### harness-audit (Chat)
- **Give it:** the full text of the skill, prompt or persona, and what it is evaluated on if known.
- **Data:** none beyond the text. It labels every block keep, rewrite or prune. The 10% length threshold for grader echo and genre lock is a starting guess, not a result from the paper.
- **Example:** "Harness-audit this bot persona. It works in one channel but not others."

### evolve-gate (Chat, makes Claude Code prompt)
- **Give it:** the old and new versions, their scores, token cost per run, and the noise-run results if you have them.
- **Data:** it needs at least 9 runs of the unchanged version to set the noise floor. If the cost coefficient has not been calibrated, the verdict is marked provisional.
- **Example:** "v2 scored 0.04 higher than v1 and costs 20% more tokens. Evolve-gate it."

### lesson-distill (Chat)
- **Give it:** one run (log, output or post), its outcome, who or what judged it, and a link or id.
- **Data:** none beyond the run. Never a run from a held-out set. Not yet tested against a plain prompt.
- **Example:** "Lesson-distill this run: the tests failed after the agent said it was done."

## Evaluation

Three skills for measuring whether a skill, bot or simulation is worth trusting. They use the grading rules from "Agents' Last Exam" (Sun et al., 2026): checkable tests first, narrow yes/no judge checks only where needed, hard gates before quality scores and a private held-out set. They add abstention metrics from "UnCommit" (Nguyen et al., 2026) and simulation robustness from "Light Society" (Guan et al., 2026).

| Skill | What it answers | Method source | Works in |
| --- | --- | --- | --- |
| [skill-bakeoff](skill-bakeoff.skill) | Does this skill or bot beat the plain model on the same tasks, by more than noise and enough to pay for its cost? | Head-to-head test against a plain prompt (gstack evals); gate-and-score grading (Sun et al. 2026); task-level bootstrap (Xia et al. 2026) | Chat + Claude Code |
| [sim-check](sim-check.skill) | Is a simulated-agent result a finding, or an artefact of one model, one prompt wording or one seed? | Robustness across models, wordings and seeds; stand-in model selection (Guan et al. 2026); contamination (Morris et al. 2025) | Chat + Claude Code |
| [abstain-check](abstain-check.skill) | Does the agent answer when it should stay quiet, or stay quiet when it could answer? | False-commit and false-abstain rates at matched answer rates (Nguyen et al. 2026) | Chat + Claude Code |

## How they connect (evaluation)
- **Start with** skill-bakeoff before keeping any new skill or bot. It uses abstain-check when tasks allow "not enough evidence".
- **Then** evolve-gate for each later edit, and harness-audit to diagnose a skill that gets CUT.
- **Use** sim-check on any LLM-simulation result before trusting it.
- **Test it:** small-sample-truth for intervals on every rate.

### skill-bakeoff (Chat + Claude Code)
- **Give it:** the skill and the plain prompt, 15 to 40 real tasks split into a dev set and a private held-out set, and what a correct output must contain.
- **Data:** your own task examples. Checks are written before any run and never changed after seeing held-out results. The 2x cost line and 15-task minimum are starting guesses.
- **Example:** "Skill-bakeoff my fed-priced skill against a plain prompt on 20 past FOMC meetings."

### sim-check (Chat + Claude Code)
- **Give it:** the claim with its number, the models and prompt used, runs and seeds, any stand-in model, and event dates with each model's training cutoff.
- **Data:** the simulation's own runs. A HOLDS verdict is about the simulation only unless compared with real data.
- **Example:** "Sim-check this: simulated retail agents bought the dip 62% of the time."

### abstain-check (Chat + Claude Code)
- **Give it:** at least 30 agent outputs, each case labelled answerable or should-abstain before scoring.
- **Data:** your own labelled cases. The 15% threshold for CALIBRATED is a starting guess.
- **Example:** "Abstain-check this watcher bot: does it post even when nothing happened?"

## Agent track records

| Skill | What it answers | Method source | Works in |
| --- | --- | --- | --- |
| [agent-alpha-check](agent-alpha-check.skill) | Does a stock-picking agent add selection skill, or only market, sector and factor exposure? | Matched random picks and factor alpha (Wang 2026); evidence reporting (Zhang 2026) | Chat (makes prompt) / Claude Code |

### agent-alpha-check (Chat, makes prompt / Claude Code)
- **Give it:** every decision with timestamps, the full stock pool, model version and training cutoff.
- **Data:** prices for the whole pool, plus factor returns. It stops if only winning or closed picks were logged.
- **Example:** "Is my stock-picking bot any good, or is it just riding AI stocks?"
- **Pairs with:** edge-monitor in quant-research for the live record.

## Sources

Papers:
- Caldarella, S., Talon, D., Aljundi, R., Ricci, E. and Mancini, M. (2026). Thinking Past the Answer: Evaluating Harmful Overthinking in Large Reasoning Models. arXiv:2606.02835.
- Chen, X. et al. (2025). Do NOT Think That Much for 2+3=? On the Overthinking of o1-like LLMs. ICML.
- Muennighoff, N. et al. (2025). s1: Simple test-time scaling. EMNLP.
- McNemar, Q. (1947). Note on the sampling error of the difference between correlated proportions or percentages. Psychometrika.
- Xia, P. et al. (2026). RRSI: Regularized Recursive Self-Improvement of Agent Harnesses. arXiv:2609.24972.
- Hastie, T., Tibshirani, R. and Friedman, J. (2009). The Elements of Statistical Learning, 2nd ed., Ch. 3.
- Ouyang, S. et al. (2026). ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory. ICLR. arXiv:2509.25140.
- Goodhart, C. (1975). Problems of monetary management: the U.K. experience.
- Sun, Y. et al. (2026). Agents' Last Exam. arXiv:2606.05405.
- Nguyen, V. et al. (2026). UnCommit: Unlearning Overcommitment to Reduce Hallucinations in Large Language Models. arXiv:2612.03002.
- Guan, H. et al. (2026). Modeling Earth-Scale Human-Like Societies with One Billion Agents. arXiv:2506.12078.
- Morris, J. X. et al. (2025). How much do language models memorize? arXiv:2505.24832.
- Kalai, A. T., Nachum, O., Vempala, S. S. and Zhang, E. (2025). Why Language Models Hallucinate. arXiv:2509.04664.
- Efron, B. and Tibshirani, R. (1993). An Introduction to the Bootstrap. Chapman and Hall.
- Wang, J. (2026). LLM Trading Agents Earn Beta, Not Alpha: A Look-Ahead-Free Benchmark. arXiv:2611.19530.
- Zhang, H. (2026). Short Windows, Unmodelled Costs, Unknown Cutoffs: A Pre-Registered Evidence Audit of 91 LLM Trading Papers. arXiv:2611.18934.

Repositories:
- garrytan/gstack (2026), public evals: test each skill against the plain model and delete what loses.

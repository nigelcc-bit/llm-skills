# Quant Research Skills

Skills for quick analysis and medium-difficulty market research, built from the textbook study sessions (TB01 Financial Statistics and Data Analytics, TB02 Foundations of Data Science, TB03 Artificial Intelligence: A Modern Approach). Every skill reports in the same house format (verdict label, confidence, data stamp, trial count, kill conditions), bundled inside each package as `references/output-format.md`.

## Quick analysis (chat)

| Skill | Purpose | Method source | Works in |
| --- | --- | --- | --- |
| [Selection Haircut](selection-haircut.skill) | How much of a "best of N" Sharpe, return or hit rate survives selection. | TB03 Ch16, TB02 Ch5, Deflated Sharpe | Chat |
| [Small-Sample Truth](small-sample-truth.skill) | Honest intervals for base rates and "X of the last Y times" claims. | TB03 Ch20, TB02 Ch12 | Chat |
| [VPI Check](vpi-check.skill) | Whether a dataset, signal or extra step is worth getting: does it change the decision? | TB03 Ch16 | Chat |

## Medium research (Claude Code studies)

| Skill | Purpose | Method source | Works in |
| --- | --- | --- | --- |
| [Tail Audit](tail-audit.skill) | Gaussian vs multivariate-t fits for betas, alphas and regressions; does the conclusion flip? | TB01 Ch8, Ch1 | Chat (plans + Claude Code prompt) / Claude Code (runs it) |
| [Regime Read](regime-read.skill) | Current regime from filtered HMM probabilities, with the look-ahead gap shown; Kalman beta. | TB03 Ch15, TB02 Ch9 | Chat (plans + Claude Code prompt) / Claude Code (runs it) |
| [Correlation Drivers](correlation-drivers.skill) | Why correlations changed: DCC-GARCH plus driver regressions in differences. | TB01 Ch3 | Chat (plans + Claude Code prompt) / Claude Code (runs it) |

## Workflow and agents

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Method to Study](method-to-study.skill) | Turns a method or idea into a pre-registered study and a Claude Code prompt for the useless-data repo. | Chat (outputs Claude Code prompt) |
| [Agent Spec](agent-spec.skill) | Designs or reviews Discord agents (Project Laplace) with PEAS, decision structure, evaluation and failure modes. | Chat (spec + Claude Code build prompt) |

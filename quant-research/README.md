# Quant Research Skills

Skills for quick analysis and medium-difficulty market research, built on methods from three books listed under Sources below. Every skill reports in the same house format (verdict label, confidence, data stamp, trial count, kill conditions), bundled inside each package as `references/output-format.md`.

## Quick analysis (chat)

| Skill | Purpose | Method source | Works in |
| --- | --- | --- | --- |
| [Selection Haircut](selection-haircut.skill) | How much of a "best of N" Sharpe, return or hit rate survives selection. | Russell and Norvig Ch16; Blum et al. Ch5; Bailey and Lopez de Prado (2014) | Chat |
| [Small-Sample Truth](small-sample-truth.skill) | Honest intervals for base rates and "X of the last Y times" claims. | Russell and Norvig Ch20; Blum et al. Ch12 | Chat |
| [VPI Check](vpi-check.skill) | Whether a dataset, signal or extra step is worth getting: does it change the decision? | Russell and Norvig Ch16 | Chat |

## Medium research (Claude Code studies)

| Skill | Purpose | Method source | Works in |
| --- | --- | --- | --- |
| [Tail Audit](tail-audit.skill) | Gaussian vs multivariate-t fits for betas, alphas and regressions; does the conclusion flip? | Galea et al. (2020) in Liu and Sathye; Hill (1975) | Chat (plans + Claude Code prompt) / Claude Code (runs it) |
| [Regime Read](regime-read.skill) | Current regime from filtered HMM probabilities, with the look-ahead gap shown; Kalman beta. | Russell and Norvig Ch15; Blum et al. Ch9 | Chat (plans + Claude Code prompt) / Claude Code (runs it) |
| [Correlation Drivers](correlation-drivers.skill) | Why correlations changed: DCC-GARCH plus driver regressions in differences. | Tronzano (2020) in Liu and Sathye; Engle (2002) | Chat (plans + Claude Code prompt) / Claude Code (runs it) |

## Workflow and agents

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Method to Study](method-to-study.skill) | Turns a method or idea into a pre-registered study and a Claude Code prompt for the useless-data repo. | Chat (outputs Claude Code prompt) |
| [Agent Spec](agent-spec.skill) | Designs or reviews Discord agents (Project Laplace) with PEAS, decision structure, evaluation and failure modes. | Chat (spec + Claude Code build prompt) |

## Sources

Books:
- Russell, S. and Norvig, P. *Artificial Intelligence: A Modern Approach*, 3rd ed. Pearson, 2010.
- Blum, A., Hopcroft, J. and Kannan, R. *Foundations of Data Science*. Cambridge University Press, 2020 (draft versions free online).
- Liu, S. and Sathye, M. (eds.) *Financial Statistics and Data Analytics*. MDPI, 2021 (open access reprint of a Journal of Risk and Financial Management special issue).

Papers:
- Bailey, D. and Lopez de Prado, M. (2014). The Deflated Sharpe Ratio. *Journal of Portfolio Management*.
- Engle, R. (2002). Dynamic Conditional Correlation. *Journal of Business and Economic Statistics*.
- Galea, M., Cademartori, D., Curci, R. and Molina, A. (2020). Robust Inference in the Capital Asset Pricing Model Using the Multivariate t-Distribution. *JRFM* 13, 123 (in Liu and Sathye).
- Hill, B. (1975). A Simple General Approach to Inference About the Tail of a Distribution. *Annals of Statistics*.
- Smith, J. and Winkler, R. (2006). The Optimizer's Curse. *Management Science*.
- Tronzano, F. (2020). Safe-Haven Assets, Financial Crises, and Macroeconomic Variables. *JRFM* 13, 40 (in Liu and Sathye).

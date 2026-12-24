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

## Trade sizing and track records

| Skill | Purpose | Method source | Works in |
| --- | --- | --- | --- |
| [Risk Budget](risk-budget.skill) | Per-trade and total risk limits from a drawdown you refuse to hit, with correlated trades counted as fewer bets. | Busseti, Ryu and Boyd (2016) | Chat / Claude Code |
| [Odds Anchor](odds-anchor.skill) | Pool a forecast with a base rate or market price, weighted by its resolved track record. | Tiwari, Bandaru and Ji (2026) | Chat |
| [Edge Monitor](edge-monitor.skill) | Anytime-valid test of a live or shadow record, plus normal drawdown length and depth. | Waudby-Smith and Ramdas; Rej, Seager and Bouchaud (2017) | Chat / Claude Code |

## Workflow and agents

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Method to Study](method-to-study.skill) | Turns a method or idea into a pre-registered study and a Claude Code prompt for the useless-data repo. | Chat (outputs Claude Code prompt) |
| [Agent Spec](agent-spec.skill) | Designs or reviews Discord agents (Project Laplace) with PEAS, decision structure, evaluation and failure modes. | Chat (spec + Claude Code build prompt) |

## How to use each skill

Each entry lists what to give the skill, where the data comes from, and an example request. Skills that run code will ask for anything missing in one message.

### Selection Haircut (Chat)
- **Give it:** the best result (Sharpe, return or hit rate), how many versions you tried in total (strategies, parameter sets, tickers, lookbacks), and how long the test period was.
- **Data:** your own backtest output. No market data needed.
- **Be honest about N:** count every variant tried, including ones dropped early.
- **Example:** "Selection haircut: best of about 40 backtests, Sharpe 1.8, 6 years of daily data."

### Small-Sample Truth (Chat)
- **Give it:** the claim as "X out of Y" with the exact event definition, plus a base rate to compare against if you have one.
- **Data:** your own event count, or a claim you saw online.
- **Example:** "The S&P rose in 9 of the last 10 midterm years. How much should I trust that versus the base rate for all years?"

### VPI Check (Chat)
- **Give it:** the decision (e.g. long / flat / short), the outcomes that matter and rough odds, rough payoffs, how accurate the new data or signal is, and what it costs (money or hours).
- **Data:** your own estimates. Rough numbers are fine.
- **Example:** "Is it worth adding South Korean exports to my selloff model? It would flip my call maybe 1 in 5 times and takes about 10 hours to build."

### Tail Audit (Chat + Claude Code)
- **Give it:** 5-10 tickers (or ETFs), the benchmark (e.g. SPY), the window and frequency (monthly is the default), and the claim being tested (e.g. "alpha is zero", "beta above 1").
- **Data:** prices from a market-data connector or download; risk-free rate from FRED (3-month T-bill, DTB3).
- **Example:** "Tail audit on monthly betas of NVDA, MSFT, GOOGL, AMZN, META, AAPL vs SPY, 2015 to now."

### Regime Read (Chat + Claude Code)
- **Give it:** one index or asset (e.g. SPY, QQQ, BTC), the window (10+ years preferred), and the question ("what regime now?", "when did it change?"). For a hedge ratio, give the pair.
- **Data:** daily prices from a market-data connector; optional VIX or MOVE.
- **Example:** "Regime read on QQQ since 2010. Is the November selloff a regime change or a flush?"

### Correlation Drivers (Chat + Claude Code)
- **Give it:** 2-5 assets (e.g. SPY and 10-year Treasuries), the window, and 3-6 candidate drivers you suspect.
- **Data:** asset prices from a market-data connector; macro drivers from FRED (e.g. breakevens T10YIE, real yields DFII10, VIX, policy uncertainty).
- **Example:** "Why did the stock-bond correlation turn positive? Test inflation surprises, real yields and the equity risk premium, daily since 2000."

### Risk Budget (Chat / Claude Code)
- **Give it:** the drawdown you refuse to hit, how likely it may be, your record in R, and how many trades are open at once.
- **Data:** your own trade log.
- **Example:** "I refuse to lose 20%, at most a 10% chance. 11 wins in 20, average win 1.5R, 4 trades open in one theme. Set my limits."

### Odds Anchor (Chat)
- **Give it:** a claim that resolves yes or no on a date, the forecast, and the log of resolved calls if there is one.
- **Data:** a market-implied number or a measured base rate.
- **Example:** "My bot says 65% that MU closes higher 20 days from now. Anchor it. No track record yet."

### Edge Monitor (Chat / Claude Code)
- **Give it:** closed trades in R in time order, the theme of each, and the edge you expected beforehand.
- **Data:** your own live or shadow log.
- **Example:** "Here are 45 shadow trades in R. I expected 0.3R each. Is the edge real, and is this drawdown normal?"

### Method to Study (Chat)
- **Give it:** the idea or method in a sentence, what you want to learn, and any data you already have in mind.
- **Data:** none yet. It writes the plan and the data checks, then the Claude Code prompt.
- **Example:** "Turn 'HMM regimes predict next-month drawdowns' into a study."

### Agent Spec (Chat)
- **Give it:** what the bot should do, who uses it, which channels and data feeds it reads, and what counts as success. For a review, point it at the bot's repo or paste the code.
- **Data:** the bot's repo (Laplace / weird-discord-bots) and any usage logs.
- **Example:** "Spec a Discord bot that posts a Fedspeak score card whenever a Fed official speaks."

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
- Baker, R. D. and McHale, I. G. (2013). Optimal Betting Under Parameter Uncertainty: Improving the Kelly Criterion. *Decision Analysis*.
- Busseti, E., Ryu, E. K. and Boyd, S. (2016). Risk-Constrained Kelly Gambling. arXiv:1603.06183.
- Rej, A., Seager, P. and Bouchaud, J.-P. (2017). You are in a drawdown. When should you start worrying? arXiv:1707.01457.
- Tiwari, A., Bandaru, A. and Ji, H. (2026). When Do Language Models Add Value? Relative Competence in Hybrid Event Forecasting. arXiv:2609.12101.
- Waudby-Smith, I. and Ramdas, A. Estimating means of bounded random variables by betting. arXiv:2010.09686.

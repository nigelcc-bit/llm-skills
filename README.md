# LLM Skills

> **Part of Nigel's research stack.** Map of every repo: [ATLAS.md](https://github.com/nigelcc-bit/octopus-brain/blob/main/ATLAS.md). AI agents: read [AGENTS.md](AGENTS.md) first.

A collection of reusable AI skills for structured thinking, questioning, discussion, summarisation, multi-perspective analysis, and data-driven financial research.

## Where this fits

Public. Never put licensed, private or raw vendor data here. The full map is in [ATLAS.md](https://github.com/nigelcc-bit/octopus-brain/blob/main/ATLAS.md). This repo is the highlighted box.

```mermaid
flowchart LR
    subgraph M["Methods"]
        SK["llm-skills<br/>methods as skills"]
        EV["octopus-evolve<br/>gates for edits"]
    end
    subgraph R["Research repos (public, frozen claims)"]
        UD["useless-data<br/>studies and lookups"]
        FW["fed-watchers<br/>Fed and macro"]
        CL["cipher-lab<br/>cryptography labs"]
    end
    subgraph P["Private"]
        VA["octopus-vault<br/>private reports"]
        FD["octopus-fd-cache<br/>private raw data"]
        TR["octopus-trades<br/>advisory agents"]
    end
    subgraph B["Readers"]
        OB["octopus-brain<br/>daily monitor and site"]
        DB["weird-discord-bots<br/>Discord bots"]
        GB["Grok bots<br/>Iris and roster"]
    end
    SK --> UD & FW & CL
    UD & FW & CL -- "exports and FINDINGS.md, read only" --> OB
    UD & FW & CL -- "FINDINGS.md raw URLs" --> DB & GB
    OB -- "api JSON" --> DB & GB
    OB --> VA
    FD -- "derived results only" --> VA
    VA -- "archive lookups, read only" --> TR
    EV -. "gates edits" .-> DB & TR & GB
    classDef here fill:#1f6feb,color:#ffffff,stroke:#0b3d91,stroke-width:3px
    class SK here
    INS103(["INS-103<br/>skill tests"]) --> SK
    PFO102(["PFO-102<br/>prompt tests"]) -.-> SK
    MCK101(["MCK-101<br/>slide decks"]) -.-> SK
    LMQ201(["LMQ-201<br/>local AI models"]) -.-> SK
    MAG202(["MAG-202<br/>local AI models"]) -.-> SK
    classDef cat fill:#fff3cd,color:#000000,stroke:#d39e00,stroke-width:2px
    class INS103,PFO102,MCK101,LMQ201,MAG202 cat
```

Solid arrows are data flowing one way. Dotted arrows are checks. Grok bots are a separate bot team in the Grok app. Shared roster skills live in `grokbot-roster/`. Persona drafts stay in `octopus-evolve/bots/`. The bots only read.

Yellow pills are outside open-source tools saved in an offline archive for this repo. A solid line is the main fit, a dotted line is an idea or support. None is wired in yet. What each codename is: [ATLAS toolbox](https://github.com/nigelcc-bit/octopus-brain/blob/main/ATLAS.md#toolbox).

### Who uses this repo

| Who | How |
|---|---|
| Claude Code | Adds or edits skills on a branch, opens a PR. |
| Nigel | Reviews and merges with a merge commit, then installs the `.skill` file in Claude. |
| Claude and Claude Code | Load skills as the methods behind studies and reports. |
| Grok bots | Skills are attached to each bot from its Knowledge tab, per the roster in [grokbot-roster/README.md](grokbot-roster/README.md). |

### Start here

The skill tables below, then Installation. This repo holds **83** skills across **7** folders.

## General-Purpose Skills

| Skill                                                | Purpose                                                                                                  |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| [Question Mode](general-purpose/question-mode.skill)                 | Explains topics clearly and answers questions using a structured, educational approach.                  |
| [Discussion Mode](general-purpose/discussion-mode.skill)             | Explores ideas conversationally, challenges assumptions, and considers opposing perspectives.            |
| [LLM Council](general-purpose/llm-council.skill)                     | Five advisors give verdicts and evidence-backed checks, combined by a fixed rule into PROCEED, CHANGE, STOP or INSUFFICIENT EVIDENCE. |
| [Tree Diagram Summary](general-purpose/summary-tree-diagram.skill) | Summarises material as a tree diagram of main ideas and sub-points. |
| [Mind Map Summary](general-purpose/summary-mindmap.skill)            | Organises key ideas and relationships into a compact mind-map structure.                                 |
| [MBB Summary Widget](general-purpose/summary-mbb-widget.skill)       | Produces an executive-style summary inspired by management-consulting communication.                     |
| [Paper Explainer](general-purpose/paper-explainer.skill) | Plain-language walkthrough of a research paper so you understand it without reading it end to end. |
| [Plain Meaning](general-purpose/plain-meaning.skill) | Explains slides, chapters or term lists concept by concept: two-sentence meaning, example, memory hook, and trap warnings for paired concepts. |
| [Sci Evaluation](general-purpose/sci-evaluation-1.skill) | Lightweight evaluation lens: restate the claim, quantify with explicit assumptions, separate real risk from hype, say how it could be falsified, end with a decision and confidence. |
| [Status Report](general-purpose/status-report.skill) | Catch-up across a set of research repos: decisions waiting, new findings, follow-up data checked against triggers, and next actions. |
| [Baby Explain](general-purpose/baby-explain.skill) | Short non-expert explanation when the previous answer was too dense and attention is short. |
| [One-Paragraph Summary](general-purpose/summary-one-paragraph.skill) | Cuts reading time by about **70%** and leaves one paragraph. |

## Finance & Business

Executive lenses, investor views, deal and estimate tools, US stock and indicator research tools, and data-heavy research notes. Details and how-to-use instructions in [finance-business/README.md](finance-business/README.md).

| Skill | Purpose | Works in |
| --- | --- | --- |
| [CEO Lens](finance-business/ceo-lens.skill) | Analyse a company or decision from the CEO seat: constraints, incentives, capital allocation, and what management cannot say. | Chat |
| [CIO Lens](finance-business/cio-lens.skill) | Convert a view into a position: mandate, risk budget, factor overlap, sizing, and pre-registered exits. | Chat |
| [CFO Lens](finance-business/cfo-lens.skill) | Audit funding and earnings quality: cash conversion, cost of capital, covenants, accounting choices, and disclosure. | Chat |
| [Retail Investor View](finance-business/retail-investor-view.skill) | Model retail as counterparty flow and audit small-book constraints, edge, and behavioural failure modes. | Chat |
| [Institutional Investor View](finance-business/institutional-investor-view.skill) | Model institutions as constrained agents: forced vs chosen flow, crowding, calendar, and capacity gaps. | Chat |
| [Hurdle Model](finance-business/hurdle-model.skill) | What must be true for a deal, project or boom to pay, and which driver decides it. Not yet tested against a plain prompt. | Chat |
| [Deal Negotiation](finance-business/deal-negotiation.skill) | Prepare, practise or review a negotiation: walk-away numbers, terms to trade, order of moves. Not yet tested against a plain prompt. | Chat |
| [Data Research Report](finance-business/data-research-report.skill) | Data-heavy research note with falsifiable calls, plus a repo-ready markdown copy, chart pack and prediction log. | Chat (doc artifact) + files |
| [Chart Pack](finance-business/chart-pack.skill) | House research charts as repo-ready PNG, SVG and CSV files plus a CHARTS.md index. | Chat + Claude Code |
| [Move Attribution](finance-business/move-attribution.skill) | Market, sector, factor or stock-specific: what drove a stock's move. | Chat |
| [Cross-Asset Check](finance-business/cross-asset-check.skill) | Do credit, rates, the dollar and commodities confirm the equity move? | Chat |
| [Breadth Internals](finance-business/breadth-internals.skill) | Breadth and concentration under the index; rotation or market-wide. | Chat |
| [Drawdown Anatomy](finance-business/drawdown-anatomy.skill) | Selloff profile, historical analogues, and what followed. | Chat + Claude Code |
| [Indicator Lead Test](finance-business/indicator-lead-test.skill) | Does an indicator really lead US stocks, point-in-time and out of sample? | Chat + Claude Code |
| [Fragility Gauge](finance-business/fragility-gauge.skill) | Absorption ratio and effective number of bets: how crowded is the market? | Chat + Claude Code |
| [Filing Language Delta](finance-business/filing-language-delta.skill) | What changed in a 10-K, 10-Q or earnings call, and does it matter? | Chat |
| [Growth Nowcast](finance-business/growth-nowcast.skill) | US growth nowcast from many indicators, and which release moved it. | Claude Code |
| [Risk Analysis Framework](finance-business/risk-analysis-framework.skill) | Full portfolio risk review: effective bets, stress correlation, crowding and a momentum crash-state check. | Chat + Claude Code |
| [Event Gap](finance-business/event-gap.skill) | The move options price for one event, and whether your gap assumption is wide enough. | Chat |
| [Drift Check](finance-business/drift-check.skill) | Is any tradable drift left after the news? Default answer for large stocks: no. | Chat |
| [Exit Plan](finance-business/exit-plan.skill) | Profit-take, stop and time limit simulated from your stated view. | Chat + Claude Code |
| [Competitive Advantage Analysis](finance-business/competitive-advantage-analysis.skill) | Profit pool, binding constraint, moat test, and best company versus best stock. | Chat |
| [DCF Deep Dive](finance-business/dcf-deep-dive.skill) | Reverse DCF first, then base-rate forecast, honest FCF, implied return, and kill conditions. | Chat |
| [Earnings Breakdown](finance-business/earnings-breakdown.skill) | The real bar into a print, and whether the reaction was a positioning fee or a verdict. | Chat |
| [Impact Assessment](finance-business/impact-assessment.skill) | How macro reaches this book: measured sensitivity, named channel, priced path. | Chat |
| [Pattern Finder](finance-business/pattern-finder.skill) | Pre-registered pattern tests with a false-discovery ledger. | Chat |
| [Stock Screener](finance-business/stock-screener.skill) | A screen as a pre-registered hypothesis, with kill conditions, not a top-10 pick list. | Chat |
| [Symptom Evaluation](finance-business/symptom-evaluation.skill) | Differential, independent panel, and the reading that separates candidate causes. | Chat |
| [Technical Analysis](finance-business/technical-analysis.skill) | Each indicator versus its base rate, then a gap-aware conditional plan. | Chat |
| [Valuation Lens](finance-business/valuation-lens.skill) | Pick the multiple by denominator quality, and say when valuation is a poor timing tool. | Chat |

## Quant Research

Quick-analysis and medium-research skills built on published methods (fat tails, regimes, selection bias, value of information). Details and how-to-use instructions in [quant-research/README.md](quant-research/README.md).

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Selection Haircut](quant-research/selection-haircut.skill) | How much of a "best of N" result survives selection (optimiser's curse, Deflated Sharpe). | Chat |
| [Small-Sample Truth](quant-research/small-sample-truth.skill) | Honest intervals for base rates and "X of the last Y times" claims. | Chat |
| [VPI Check](quant-research/vpi-check.skill) | Whether data or analysis is worth getting, judged by whether it can change the decision. | Chat |
| [Tail Audit](quant-research/tail-audit.skill) | Gaussian vs multivariate-t fits: does the conclusion flip under fat tails? | Chat + Claude Code |
| [Regime Read](quant-research/regime-read.skill) | Current regime from filtered HMM probabilities, with the look-ahead gap shown. | Chat + Claude Code |
| [Correlation Drivers](quant-research/correlation-drivers.skill) | Why correlations changed: DCC-GARCH plus driver regressions in differences. | Chat + Claude Code |
| [Risk Budget](quant-research/risk-budget.skill) | Turns a drawdown you refuse to hit into per-trade and total risk limits. | Chat + Claude Code |
| [Odds Anchor](quant-research/odds-anchor.skill) | Moves a forecast away from the base rate only as far as its track record has earned. | Chat |
| [Edge Monitor](quant-research/edge-monitor.skill) | Is a trading edge proven yet? Stays valid when checked after every trade. | Chat + Claude Code |
| [Method to Study](quant-research/method-to-study.skill) | Turns an idea into a pre-registered study and a Claude Code build prompt. | Chat (makes Claude Code prompt) |
| [Agent Spec](quant-research/agent-spec.skill) | Designs or reviews Discord AI agents: what they optimise and how they fail. | Chat (makes Claude Code prompt) |

## Fedwatchers

Skills covering the FOMC cycle from pricing to post-meeting reaction. Details and how-to-use instructions in [fedwatchers/README.md](fedwatchers/README.md).

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Fed Priced](fedwatchers/fed-priced.skill) | Implied policy path and meeting probabilities versus the dot plot. | Chat |
| [Statement Delta](fedwatchers/statement-delta.skill) | FOMC statement redline scored hawkish or dovish against pricing. | Chat |
| [Fedspeak Score](fedwatchers/fedspeak-score.skill) | Role-weighted hawk-dove score for Fed speeches, focused on shifts. | Chat / Discord bot |
| [FOMC Reaction](fedwatchers/fomc-reaction.skill) | Policy surprise and the 10y split into path vs term premium. | Chat + Claude Code |
| [Reaction Function](fedwatchers/reaction-function.skill) | Taylor-rule band vs actual and priced rates; is the Fed behind the curve? | Chat + Claude Code |
| [Data Surprise Map](fedwatchers/data-surprise-map.skill) | Which macro releases move the 2y now, per unit of surprise. | Chat + Claude Code |
| [Data Release Brief](fedwatchers/data-release-brief.skill) | New US data release: definition, print vs consensus, excluding cuts, 3-5 year history, chart, Fed read. | Chat |
| [FOMC Preview](fedwatchers/fomc-preview.skill) | Full pre-meeting brief with scenarios and scoreable conditional reads. | Chat (doc artifact) |

## Qualitative Frameworks

Reasoning frameworks for markets and economics: game theory, feedback loops, expectations, incentives, cycles, policy limits, knock-on effects and scenarios. Details and how-to-use instructions in [qualitative-frameworks/README.md](qualitative-frameworks/README.md).

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Game Theory Lens](qualitative-frameworks/game-theory-lens.skill) | Players, payoffs and equilibrium: who blinks first and what changes the game. | Chat |
| [Reflexivity Loop](qualitative-frameworks/reflexivity-loop.skill) | Feedback loops where prices change fundamentals, and what breaks them. | Chat |
| [Beauty Contest](qualitative-frameworks/beauty-contest.skill) | Facts vs consensus vs priced vs positioning: is your view already in the price? | Chat |
| [Incentive Map](qualitative-frameworks/incentive-map.skill) | What incentives predict each actor will do, versus what they say. | Chat |
| [Cycle Stage](qualitative-frameworks/cycle-stage.skill) | Where a market or theme sits in its boom-bust cycle, with an evidence checklist. | Chat |
| [Policy Constraints](qualitative-frameworks/policy-constraints.skill) | What governments and central banks can realistically do, and what is priced. | Chat |
| [Ripple Map](qualitative-frameworks/ripple-map.skill) | Second and third-order effects of a shock: who pays, who benefits, what is unpriced. | Chat |
| [Scenario Signposts](qualitative-frameworks/scenario-signposts.skill) | Scenarios with base-rate probabilities, signposts, checkpoints and scoring. | Chat (doc for a full watchlist) |

## Agent Quality

Checks on whether an LLM or agent output can be trusted, and whether a skill or edit is really an improvement: verdict flips, overthinking, overfitting, edit gates, head-to-head tests against a plain prompt, simulation robustness and abstention. Details and how-to-use instructions in [agent-quality/README.md](agent-quality/README.md).

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Flip Check](agent-quality/flip-check.skill) | Finds every verdict reversal in a long analysis and labels it new evidence, logical drift, misread input or calculation error. | Chat (makes Claude Code prompt for the exact protocol) |
| [Overthink Study](agent-quality/overthink-study.skill) | Pre-registered test of whether more reasoning makes an LLM's market calls worse. | Chat (makes Claude Code prompt) |
| [Harness Audit](agent-quality/harness-audit.skill) | Audits a skill, prompt or persona for overfitting; labels each block keep, rewrite or prune. | Chat |
| [Evolve Gate](agent-quality/evolve-gate.skill) | Decides whether to keep an edit: leak, noise-floor and cost gates, with a ledger line. | Chat (makes Claude Code prompt) |
| [Lesson Distill](agent-quality/lesson-distill.skill) | Turns one run and its outcome into one short, evidence-linked lesson. Untested. | Chat |
| [Skill Bakeoff](agent-quality/skill-bakeoff.skill) | Tests a skill or bot against the plain model on the same tasks: KEEP, CUT or INCONCLUSIVE. | Chat + Claude Code |
| [Sim Check](agent-quality/sim-check.skill) | Checks whether an LLM-simulation result survives other models, prompt wordings and seeds. | Chat + Claude Code |
| [Abstain Check](agent-quality/abstain-check.skill) | Measures false commits and false abstains: does the agent know when to stay quiet? | Chat + Claude Code |
| [Agent Alpha Check](agent-quality/agent-alpha-check.skill) | Is a stock-picking agent adding skill, or only market and factor exposure? | Chat + Claude Code |

## Grok Bot Roster

Shared skills for the **9**-specialist Grok bot team plus Chief of Staff Belle. Details, the specialist map, pstack companions, and Belle's weekly loop are in [grokbot-roster/README.md](grokbot-roster/README.md).

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Octopus Team](grokbot-roster/octopus-team.skill) | Roles, folder layout, execution order, claim labels, and handoff rules for a multi-bot project. | Chat |
| [Octopus Principles](grokbot-roster/octopus-principles.skill) | Durable tradeoffs, claim labels, and hard lines before a routine choice is escalated. | Chat |
| [Octopus Goals](grokbot-roster/octopus-goals.skill) | Weekly scoreboard for bots, routines, and research repos. | Chat |
| [Empirical Research](grokbot-roster/empirical-research.skill) | Pre-check a new study, bot, skill, or routine against principles, goals, and real data access. | Chat |
| [Debate Desk](grokbot-roster/debate-desk.skill) | Live X debate scan across US equities, Fed and US macro, and global markets that hit stocks. | Chat |

## Installation

1. Select the skill you want from the tables above.
2. Download the `.skill` file.
3. Open the Skills section in your compatible AI application.
4. Upload or install the downloaded file.
5. Ask the AI to use the selected skill when needed.

## Example Requests

* “Use Question Mode to explain futures hedging and basis risk.”
* “Use Discussion Mode to examine whether AI infrastructure spending is sustainable.”
* “Use LLM Council to evaluate my investment thesis from several perspectives.”
* “Summarise this report as a tree diagram.”
* “Turn these lecture notes into a mind-map summary.”
* “Create an executive summary using the MBB summary skill.”
* “Use CEO Lens on whether this company should keep buying back stock.”
* “Use CIO Lens to size this idea against my current book.”
* “Use CFO Lens to check whether these earnings are cash.”
* “Use Retail Investor View to tell me if retail is the marginal buyer here.”
* “Use Institutional Investor View to separate forced selling from a real change in view.”
* “Prepare a data-heavy research report on semiconductor bottlenecks.”
* “Selection haircut: my best of 40 backtests has a Sharpe of 1.8 over 6 years.”
* “Run a tail audit on these sector ETF betas.”
* “What's priced for the next FOMC versus the dots?”
* “Build an FOMC preview for the December meeting.”
* “Move attribution on NVDA for the last 5 days.”
* “Does ISM new orders lead S&P 500 3-month returns? Run the indicator lead test.”
* “Game theory lens on the hyperscaler AI capex race: who cuts first?”
* “Is my view that rate cuts will be smaller than expected already priced? Use Beauty Contest.”
* “Ripple map of a 25% tariff on semiconductor imports.”
* “Scenarios for a US recession by end-2027, with signposts I can track.”
* “Explain this paper to me in plain language.”
* “Plain-meaning: break down these lecture slides so I remember them.”
* “Sci-evaluation: is this claim real or hype?”
* “Flip-check this agent log: did it talk itself out of the right call?”
* “/overthink-study: does high reasoning effort hurt FOMC decision calls versus low effort?”
* “Skill-bakeoff my fed-priced skill against a plain prompt on 20 past FOMC meetings.”
* “Abstain-check this watcher bot: does it post even when nothing happened?”
* “CPI is out. Brief me on it with the excluding cuts and what it means for the Fed.”
* “Chart pack for this study, ready for the README.”
* “Harness-audit this bot persona, then evolve-gate my v2 edit.”
* “Risk budget: I refuse to lose 20%, at most a 10% chance. Set my limits.”
* “What gap is priced for NVDA earnings, and am I sized for it?”
* “Hurdle model: what must be true for this project to pay, and how much can I pay for it?”
* “Negotiate with me: I’m the buyer, you’re the seller.”
* “Is my stock-picking bot any good, or is it just riding the sector?”
* “DCF deep dive on MSFT: what does today's price already imply?”
* “Earnings breakdown for AVGO into the print.”
* “Stock screener: quality compounders, max drawdown 20%.”
* “Debate desk, A La Carte: what are independent analysts arguing about the next CPI?”
* “Baby-explain that last paragraph.”
* “Summarise this FOMC statement in one paragraph.”

## About This Repository

These skills are designed to make AI outputs more structured, rigorous, and useful. Existing skills may be improved over time, and additional general-purpose and finance skills will be added to the repository.

## Disclaimer

The finance and research skills are provided for educational and analytical purposes only. Their outputs do not constitute personalised financial advice. Users should independently verify market data, company filings, calculations, forecasts, and investment assumptions.

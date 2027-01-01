# Finance & Business Skills

Executive lenses, investor views, deal and estimate tools, US stock and indicator research tools, and data-heavy research notes for company, portfolio, and market questions. Default output for the lenses and views is in-chat; the data research report produces a document artifact.

## Executive lenses (chat)

| Skill | Purpose | Works in |
| --- | --- | --- |
| [CEO Lens](ceo-lens.skill) | Analyse a company or decision from the seat accountable for it: option set, binding constraint, incentive contract, capital allocation, and what management cannot say. | Chat |
| [CIO Lens](cio-lens.skill) | Convert a view into a position: mandate, marginal risk unit, factor overlap, base rate before conviction, sizing, and pre-registered exit. | Chat |
| [CFO Lens](cfo-lens.skill) | Audit funding and earnings quality: cash conversion breaks, cost of the next dollar, accounting policy choices, covenants, and disclosure. | Chat |

## Investor views (chat)

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Retail Investor View](retail-investor-view.skill) | Model retail as measurable counterparty flow, and audit your own small-book constraints, edge, and behavioural failure modes. | Chat |
| [Institutional Investor View](institutional-investor-view.skill) | Model institutions as constrained agents: which cohort owns this, forced vs chosen flow, crowding, calendar, and capacity gaps. | Chat |

## Deals and estimates

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Hurdle Model](hurdle-model.skill) | What must be true for a deal, project or spending boom to pay, how far off today is, and which driver decides it. | Chat (bundled Python calculator) |
| [Deal Negotiation](deal-negotiation.skill) | Prepare, practise or review a negotiation: alternatives, walk-away numbers, terms to trade and the order of moves. | Chat |

## Research deliverable

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Data Research Report](data-research-report.skill) | Data-heavy, chart-driven research note (navy on white) with falsifiable calls, plus a markdown copy, chart pack and prediction log for a repo. | Chat (doc artifact) + files |
| [Chart Pack](chart-pack.skill) | The house research charts as repo-ready PNG, SVG and CSV files plus a CHARTS.md index, each tied to a research method. The lightweight, chart-only version of Data Research Report. | Chat + Claude Code (writes files) |

## Market research: US stocks and indicators

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Move Attribution](move-attribution.skill) | Split a stock's move into market, sector, factor and stock-specific parts, and score the residual. | Chat |
| [Cross-Asset Check](cross-asset-check.skill) | Do credit, rates, the dollar and commodities confirm the equity move? | Chat |
| [Breadth Internals](breadth-internals.skill) | Breadth and concentration under the index, plus within vs between-sector dispersion. | Chat (full calculation in Claude Code) |
| [Drawdown Anatomy](drawdown-anatomy.skill) | Profile a selloff, find historical analogues, and show what followed. | Chat + Claude Code |
| [Indicator Lead Test](indicator-lead-test.skill) | Does an indicator really lead US stocks, with point-in-time data and out-of-sample tests? | Chat + Claude Code |
| [Fragility Gauge](fragility-gauge.skill) | Absorption ratio and effective number of bets from S&P 500 correlations. | Chat + Claude Code |
| [Filing Language Delta](filing-language-delta.skill) | What changed in a 10-K, 10-Q or earnings call, and whether it matters. | Chat (screens in Claude Code) |
| [Growth Nowcast](growth-nowcast.skill) | Dynamic-factor US growth nowcast and which release moved it. | Claude Code |

## Company, valuation and diagnosis

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Competitive Advantage Analysis](competitive-advantage-analysis.skill) | Profit pool, binding constraint, moat test, and best company versus best stock. | Chat |
| [DCF Deep Dive](dcf-deep-dive.skill) | Reverse DCF first, then base-rate forecast, honest FCF, WACC range, implied return, and kill conditions. | Chat |
| [Earnings Breakdown](earnings-breakdown.skill) | The real bar into a print, and after the print whether the move was a positioning fee or a verdict. | Chat |
| [Impact Assessment](impact-assessment.skill) | How macro reaches this book: measured sensitivity, named channel, priced path, two-key rule. | Chat |
| [Pattern Finder](pattern-finder.skill) | Pre-registered pattern tests with a false-discovery ledger. Most single-name patterns die. | Chat |
| [Stock Screener](stock-screener.skill) | A screen as a pre-registered hypothesis, with kill conditions, not a top-10 pick list. | Chat |
| [Symptom Evaluation](symptom-evaluation.skill) | Treat a market move as a symptom: differential, independent panel, and the reading that separates causes. | Chat |
| [Technical Analysis](technical-analysis.skill) | Each indicator as a conditional-frequency claim versus the base rate, then a gap-aware plan. | Chat |
| [Valuation Lens](valuation-lens.skill) | Pick the multiple by denominator quality, and say when valuation is a poor timing tool. | Chat |

## Trades and portfolio risk

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Event Gap](event-gap.skill) | Strip normal volatility out of two option expiries to get the move priced for one event, then set a gap to size for. | Chat, with option quotes |
| [Drift Check](drift-check.skill) | After earnings or other news, check size, speed, text against numbers and noise before entering late. | Chat |
| [Exit Plan](exit-plan.skill) | Simulate your stated view to set a profit-take, stop and time limit, and test whether a stop helps at all. | Chat (makes prompt) / Claude Code |
| [Risk Analysis Framework](risk-analysis-framework.skill) | Portfolio risk review by independent bets and economic driver, with stress tests, crowding and a momentum crash-state check. | Chat + Claude Code |

These skills use the house output format bundled as `references/output-format.md` (verdict, confidence, data stamp, kill conditions). Risk Analysis Framework has its own output layout.

## How to use each skill

Each entry lists what to give the skill, where the data comes from, and an example request. Lenses and views stay in chat unless you ask for a document. Pair them when useful: CEO/CFO for the single-name read, CIO for sizing, retail/institutional for who is on the other side.

### CEO Lens (Chat)
- **Give it:** a ticker or named decision, and whether you want an outside-in read, a "what would you do in the seat" call, or a non-market decision frame.
- **Data:** filings (10-K/10-Q, DEF 14A for compensation), cash flow and share count, guidance language; market-data connectors when available. Empty cells beat invented numbers.
- **Example:** "CEO Lens on NVDA: is the buyback versus capex split good capital allocation, and what can't management say?"

### CIO Lens (Chat)
- **Give it:** the idea (or an existing book to review), the mandate or risk budget if you have one, current positions or factor exposures, and any hard constraints (drawdown, cash, liquidity).
- **Data:** your book and sizing rules; optional factor/beta estimates from a market-data connector. It will ask for missing mandate terms in one message.
- **Example:** "CIO Lens: size a 3% add in SMH against my AI infrastructure book. What does it displace and where is the exit?"

### CFO Lens (Chat)
- **Give it:** a ticker or funding question, and what you care about (earnings quality, runway, covenant headroom, how the buildout is paid for).
- **Data:** income statement, cash flow, balance sheet, credit agreement / covenant definitions when available, non-GAAP bridges, maturity ladder. Prefer filings over memory.
- **Example:** "CFO Lens on this hyperscaler: are earnings cash, and how is the next year of capex funded?"

### Retail Investor View (Chat)
- **Give it:** the name or theme, and which job you want: model retail as flow, audit one of your own decisions, or check whether a strategy uses a real retail edge.
- **Data:** attention and flow proxies when available; your account constraints for audit mode. Sentiment surveys alone are not enough.
- **Example:** "Retail Investor View: is retail the marginal buyer in this small-cap meme move, and what will the crowd do next?"

### Institutional Investor View (Chat)
- **Give it:** the name or trade, and whether you want positioning, counterparty, or asymmetry (gap vs what a fund can own).
- **Data:** ownership and filings (with lag stated), index/rebalance calendar, known mandate constraints; do not treat stale 13F data as live books.
- **Example:** "Institutional Investor View: who owns this, is the selling forced, and could a large fund even hold the size I'm considering?"

### Hurdle Model (Chat)
- **Give it:** the question, what counts as paying (a return, break-even or payback time), and any numbers you already have.
- **Data:** filings, official data and comparable projects. Every input is labelled filed, reported, estimated or guess. For one listed stock, use a DCF instead.
- **Example:** "Hurdle model for a new coffee shop: how many cups a day must it sell to earn 15%, and what matters most?"

### Deal Negotiation (Chat)
- **Give it:** what is being negotiated, your side, what happens if there is no deal, your limit, and any offers so far.
- **Data:** your own facts plus public evidence on the other side. It will not invent rival bids or deadlines, and practice results are not evidence of how real people act.
- **Example:** "Negotiate with me. I'm a private equity buyer, you're a family selling their business. Normal difficulty."

### Data Research Report (Chat → document)
- **Give it:** the market, sector, company, or thematic question, the horizon, and any exhibits you already know you need.
- **Data:** current figures from primary sources and connectors (filings, IR, official stats, FRED), saved with retrieval timestamps, then charts assembled into a research note. This is the multi-page path, not a quick inline answer.
- **Outputs:** .docx and PDF, plus `REPORT.md`, a `charts/` folder (PNG, SVG and CSV per exhibit), `sources.md`, `predictions.csv` (one row per call, ready to score later) and `MANIFEST.md`. Keep reports in a private repo or drive, since they quote third-party research.
- **Example:** "Prepare a data-heavy research report on semiconductor packaging bottlenecks with a falsifiable conclusion."

### Move Attribution (Chat)
- **Give it:** the ticker and window (a day, a week, or an event such as earnings day); optionally the sector ETF and peers.
- **Data:** daily prices for the stock, SPY and the sector ETF from a market-data connector; Fama-French factors from the Ken French data library.
- **Example:** "Move attribution on NVDA for the last 5 days: how much was the stock itself versus semis and the market?"

### Cross-Asset Check (Chat)
- **Give it:** the equity move (index or sector), the window, and what the move is supposed to mean.
- **Data:** FRED (BAMLH0A0HYM2, DGS2, DGS10, T10YIE, DTWEXBGS, VIXCLS) plus copper, gold, IWM and sector ETFs from a market-data connector.
- **Example:** "Is this week's Nasdaq rally confirmed by credit, rates and copper?"

### Breadth Internals (Chat)
- **Give it:** the universe (default S&P 500), the window and the claim (e.g. "the rally is narrow").
- **Data:** constituent prices for the full calculation; RSP vs SPY and published breadth figures for a quick read.
- **Example:** "Breadth internals for the S&P 500 since the November low: broadening or still mega-cap led?"

### Drawdown Anatomy (Chat + Claude Code)
- **Give it:** the index or basket and the drawdown start (or "from the last high"); any extra features to include.
- **Data:** long daily index history; FRED VIXCLS, high-yield spreads and DGS10.
- **Example:** "Drawdown anatomy for the Nasdaq 100 selloff from its last high: flush or bear market, based on analogues?"

### Indicator Lead Test (Chat + Claude Code)
- **Give it:** the indicator, the target (e.g. S&P 500 forward 3-month return), sample start, and why it should lead.
- **Data:** ALFRED vintages and release dates for the indicator; index prices from a market-data connector.
- **Example:** "Does ISM new orders lead S&P 500 3-month returns once release lags and revisions are handled?"

### Fragility Gauge (Chat + Claude Code)
- **Give it:** the universe (default S&P 500), the rolling window, and the claim if any.
- **Data:** daily constituent returns from a market-data connector (sector ETFs as a labelled proxy if not).
- **Example:** "How fragile is the S&P 500 right now? Show the absorption ratio over time."

### Filing Language Delta (Chat)
- **Give it:** ticker(s), document type (10-K, 10-Q or earnings call), the two periods, and topics to track.
- **Data:** SEC EDGAR full-text filings; earnings-call transcripts from a provider you can access.
- **Example:** "What changed in MSFT's latest 10-K risk factors versus last year, especially on AI capex?"

### Growth Nowcast (Claude Code)
- **Give it:** the target (default real GDP, current quarter) and the indicator list or the default set.
- **Data:** FRED/ALFRED series (PAYEMS, UNRATE, ICSA, INDPRO, RRSFS, PCEC96, HOUST, PERMIT, W875RX1, DGORDER, GDPC1) plus surveys you can access.
- **Example:** "Build the US growth nowcast and tell me which release moved it most this month."

### Chart Pack (Chat + Claude Code)
- **Give it:** the study or table the charts should come from, and the method each chart should show (base rate, event study, lead-lag, scorecard and so on). Say whether it is for a README or a quick look in chat.
- **Data:** your own CSVs or study outputs. Values that are estimated rather than copied from a source are starred and flagged in the source line.
- **Example:** "Chart pack for the term-premium study: base-rate bar, event-study line and a lead-lag chart, ready for the README."

### Event Gap (Chat)
- **Give it:** ticker, event date and session, at-the-money implied volatility for two expiries, and past event gaps.
- **Data:** option quotes from a broker, past prices from a market-data connector. It stops if quotes are missing.
- **Example:** "What gap is priced for NVDA earnings, and is a 9% gap assumption wide enough?"

### Drift Check (Chat)
- **Give it:** ticker, release time, the move so far, and why you expect more.
- **Data:** the release, consensus on the same basis, prices.
- **Example:** "AVGO is up 6% since the print yesterday. Is it too late to buy?"

### Exit Plan (Chat makes prompt / Claude Code)
- **Give it:** the move if right, the move if wrong, chance of being right, days, daily volatility and any event date.
- **Data:** your own view, plus measured volatility.
- **Example:** "I expect +8% in 20 days, 55% likely. If wrong, about -8%. Daily volatility 2.5%. Where do I get out?"

### Risk Analysis Framework (Chat + Claude Code)
- **Give it:** holdings with weights, total value, base currency, horizon, and the largest drawdown you can take.
- **Data:** price history from a market-data connector; 13F holdings (filed with a lag) for crowding.
- **Example:** "Stress test my book. How many independent bets do I really have, and is it crowded?"

### Competitive Advantage Analysis (Chat)
- **Give it:** the sector or value-chain layer, the peer set if you have one, and whether you want the landscape or the best stock.
- **Data:** filings and a market-data connector. Empty cells beat invented share figures.
- **Example:** "Competitive advantage analysis of AI networking: who holds the binding constraint, and which stock has the largest gap versus its price?"

### DCF Deep Dive (Chat)
- **Give it:** the ticker, and whether you want the reverse DCF, a full memo, or a check of someone else's model.
- **Data:** filings for cash flow, share count, leases and SBC; a market-data connector for price. All arithmetic runs in code.
- **Example:** "DCF deep dive on MSFT: what growth and margin does today's price already imply?"

### Earnings Breakdown (Chat)
- **Give it:** the ticker, whether the print is still ahead or already out, and any position you already hold.
- **Data:** the release, guidance language, past reactions, and the implied move if you can source it.
- **Example:** "Earnings breakdown for AVGO into the print: what is the real bar, and what would a guidance hold versus cut imply?"

### Impact Assessment (Chat)
- **Give it:** holdings and weights, base currency, horizon, and the macro worry.
- **Data:** price history, yields, credit, the dollar, and the priced policy path. Every macro level is dated.
- **Example:** "Impact assessment: how do higher real yields actually reach this AI infrastructure book?"

### Pattern Finder (Chat)
- **Give it:** the ticker or basket, the window, and the pattern categories you care about.
- **Data:** prices and filings from connectors you can access. Options and some ownership fields may need a starred web source.
- **Example:** "Pattern finder on SMH: any Fed-day or month-end effect that survives a multiple-testing correction?"

### Stock Screener (Chat)
- **Give it:** the hypothesis, max drawdown as a percent, horizon, existing book, and any exclusions.
- **Data:** a market-data connector. Names the connector cannot fill stay blank.
- **Example:** "Stock screener: quality compounders with rising gross margin, max drawdown 20%, taxable account."

### Symptom Evaluation (Chat)
- **Give it:** the observation, the population, and the window. If you already named a cause, say so.
- **Data:** at least three independent channels, at least one of them not price.
- **Example:** "Symptom evaluation: suppliers are soaring while their customers stagnate. What else would tell us which diagnosis is right?"

### Technical Analysis (Chat)
- **Give it:** the ticker, the timeframes the data can support, and whether you want a report card or a conditional plan.
- **Data:** prices pulled and computed in code. No levels from memory.
- **Example:** "Technical analysis on NVDA: did any tested signal beat its base rate, and where is the invalidation zone?"

### Valuation Lens (Chat)
- **Give it:** the ticker or sector, and whether you want the right metric, a cheap/expensive read, or when to ignore valuation.
- **Data:** the denominator from filings, and the price. Say which growth input PEG is using.
- **Example:** "Valuation lens on a memory name near the cycle peak: which multiple is lying?"

## Suggested pairing

1. Single name: `ceo-lens` + `cfo-lens` for operations and funding, then `cio-lens` to size.
2. Flow / crowding: `retail-investor-view` and `institutional-investor-view` together when the question is who sets the price.
3. Full write-up: `/data-research-report` when the answer needs exhibits and a document rather than an in-chat verdict.
4. Selloff read: `drawdown-anatomy` + `breadth-internals` + `cross-asset-check`, then `move-attribution` on the names you care about.
5. New indicator: run `indicator-lead-test` before adding anything to a study or to `growth-nowcast`.
6. New trade: `drift-check` if the news is out, then `event-gap`, `risk-budget` (in quant-research) and `exit-plan`. Use `risk-analysis-framework` for the whole book.
7. Deal or project: `hurdle-model` for the most you should pay, then `deal-negotiation` with that number as the walk-away. Add `game-theory-lens` and `incentive-map` (in qualitative-frameworks) to read the other side.
8. Single-name research: `earnings-breakdown` into a print, `dcf-deep-dive` and `valuation-lens` for what the price implies, `competitive-advantage-analysis` for the peer set, then `cio-lens` to size.
9. A move with no named cause: `symptom-evaluation` first, then `technical-analysis` only after the cause is checked.
10. Idea generation: `stock-screener` for candidates, then `pattern-finder` only on a pre-registered hypothesis.

## Sources (deals and estimates)

- Brealey, R. A., Myers, S. C. and Allen, F. *Principles of Corporate Finance*. McGraw-Hill.
- Capen, E. C., Clapp, R. V. and Campbell, W. M. (1971). Competitive Bidding in High-Risk Situations. *Journal of Petroleum Technology*.
- Fisher, R. and Ury, W. *Getting to Yes*. Houghton Mifflin, 1981.
- Flyvbjerg, B. (2006). From Nobel Prize to Project Management: Getting Risks Right. *Project Management Journal*.
- Galinsky, A. D. and Mussweiler, T. (2001). First offers as anchors: The role of perspective-taking and negotiator focus. *Journal of Personality and Social Psychology*.
- Lax, D. A. and Sebenius, J. K. *The Manager as Negotiator*. Free Press, 1986.
- Raiffa, H. *The Art and Science of Negotiation*. Harvard University Press, 1982.
- Rappaport, A. and Mauboussin, M. J. *Expectations Investing*. Harvard Business School Press, 2001.
- Saltelli, A. and Annoni, P. (2010). How to avoid a perfunctory sensitivity analysis. *Environmental Modelling & Software*.
- Schelling, T. C. *The Strategy of Conflict*. Harvard University Press, 1960.

## Sources (market research skills)

- Benjamini, Y. and Hochberg, Y. (1995). Controlling the False Discovery Rate. *Journal of the Royal Statistical Society B*.
- Blum, A., Hopcroft, J. and Kannan, R. *Foundations of Data Science*. Cambridge University Press, 2020.
- Carhart, M. (1997). On Persistence in Mutual Fund Performance. *Journal of Finance*.
- Cohen, L., Malloy, C. and Nguyen, Q. (2020). Lazy Prices. *Journal of Finance*.
- Diebold, F. and Mariano, R. (1995). Comparing Predictive Accuracy. *Journal of Business and Economic Statistics*.
- Fama, E. and French, K. (2015). A Five-Factor Asset Pricing Model. *Journal of Financial Economics*.
- Giannone, D., Reichlin, L. and Small, D. (2008). Nowcasting: The Real-Time Informational Content of Macroeconomic Data. *Journal of Monetary Economics*.
- Kritzman, M., Li, Y., Page, S. and Rigobon, R. (2011). Principal Components as a Measure of Systemic Risk. *Journal of Portfolio Management*.
- Laloux, L., Cizeau, P., Bouchaud, J.-P. and Potters, M. (1999). Noise Dressing of Financial Correlation Matrices. *Physical Review Letters*.
- Loughran, T. and McDonald, B. (2011). When Is a Liability Not a Liability? *Journal of Finance*.
- Russell, S. and Norvig, P. *Artificial Intelligence: A Modern Approach*, 3rd ed. 2010.
- Theil, H. *Economics and Information Theory*. 1967.
- Welch, I. and Goyal, A. (2008). A Comprehensive Look at the Empirical Performance of Equity Premium Prediction. *Review of Financial Studies*.

## Sources (trades and portfolio risk)

- Akepanidtaworn, K., Di Mascio, R., Imas, A. and Schmidt, L. (2021). Selling Fast and Buying Slow. NBER Working Paper 29076.
- Brown, G. W., Howard, P. and Lundblad, C. T. (2022). Crowded Trades and Tail Risk. *Review of Financial Studies*.
- Carr, P. and Lopez de Prado, M. (2014). Determining Optimal Trading Rules without Backtesting. arXiv:1408.1159.
- Chen, Y., Kelly, B. and Xiu, D. (2026). Expected Returns and Large Language Models. arXiv:2612.17923.
- Daniel, K. and Moskowitz, T. J. (2016). Momentum Crashes. *Journal of Financial Economics*.
- Dubinsky, A., Johannes, M., Kaeck, A. and Seeger, N. J. (2019). Option Pricing of Earnings Announcement Risks. *Review of Financial Studies*.
- Kaminski, K. M. and Lo, A. W. (2014). When Do Stop-Loss Rules Stop Losses? *Journal of Financial Markets*.
- Leung, T. and Santoli, M. (2014). Accounting for Earnings Announcements in the Pricing of Equity Options. arXiv:1412.8414.
- Martineau, C. (2022). Rest in Peace Post-Earnings Announcement Drift. *Critical Finance Review*.

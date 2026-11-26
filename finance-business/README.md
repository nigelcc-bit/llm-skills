# Finance & Business Skills

Executive lenses, investor views, and data-heavy research notes for company, portfolio, and market questions. Default output for the lenses and views is in-chat; the data research report produces a document artifact.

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

## Research deliverable

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Data Research Report](data-research-report.skill) | Data-heavy, chart-driven thematic or company research note with evidence, risks, and a falsifiable conclusion. | Chat (doc artifact) |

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

### Data Research Report (Chat → document)
- **Give it:** the market, sector, company, or thematic question, the horizon, and any exhibits you already know you need.
- **Data:** web-sourced current figures (filings, IR, official stats), then charts assembled into a polished research note. This is the multi-page path, not a quick inline answer.
- **Example:** "Prepare a data-heavy research report on semiconductor packaging bottlenecks with a falsifiable conclusion."

## Suggested pairing

1. Single name: `ceo-lens` + `cfo-lens` for operations and funding, then `cio-lens` to size.
2. Flow / crowding: `retail-investor-view` and `institutional-investor-view` together when the question is who sets the price.
3. Full write-up: `/data-research-report` when the answer needs exhibits and a document rather than an in-chat verdict.

# Fedwatchers Skills

Skills that cover the full FOMC cycle: what is priced, what is being said, what the data is doing, and how the market reacted. Verdicts use HAWKISH SURPRISE / IN LINE / DOVISH SURPRISE / MIXED with a confidence score, and every data stamp includes the time, because Fed pricing moves intraday. The house format is bundled inside each package as `references/output-format.md`.

## Quick reads (chat)

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Fed Priced](fed-priced.skill) | Meeting-by-meeting implied path and probabilities from futures, versus the dot plot. | Chat |
| [Statement Delta](statement-delta.skill) | Redline of the new FOMC statement versus the last, scored hawkish or dovish against pricing. | Chat |
| [Fedspeak Score](fedspeak-score.skill) | Role-weighted hawk-dove score for a Fed speech, focused on shifts from the speaker's own prior stance. | Chat (also a Discord bot post) |
| [Data Release Brief](data-release-brief.skill) | Briefs a new US data release: plain-language definition, print vs consensus and prior, headline next to its excluding cuts, 3-5 years of history, a chart, and what it means for the Fed. | Chat |

## Research (Claude Code studies)

| Skill | Purpose | Works in |
| --- | --- | --- |
| [FOMC Reaction](fomc-reaction.skill) | Decision-day event study: policy surprise, then the 10y split into path vs term premium and real vs breakeven. | Chat (plans + Claude Code prompt) / Claude Code (runs it) |
| [Reaction Function](reaction-function.skill) | Taylor-rule family plus Kalman time-varying coefficients: rule band vs actual vs priced. | Chat (plans + Claude Code prompt) / Claude Code (runs it) |
| [Data Surprise Map](data-surprise-map.skill) | Which releases move the 2y now, per unit of surprise, on a rolling window. | Chat (plans + Claude Code prompt) / Claude Code (runs it) |

## Umbrella

| Skill | Purpose | Works in |
| --- | --- | --- |
| [FOMC Preview](fomc-preview.skill) | Full pre-meeting brief: priced path, surprise thresholds, scenario table, pre-registered conditional reads. Pair with FOMC Reaction afterwards to score it. | Chat (doc artifact) |

## How to use each skill

Each entry lists what to give the skill, where the data comes from, and an example request. Fed pricing moves intraday, so re-run the quick reads on the day you use them.

### Fed Priced (Chat)
- **Give it:** the meeting or date range you care about (default: the next 4 meetings).
- **Data:** fed funds futures or SOFR/OIS prices from a market-data connector (CME FedWatch as a cross-check); current rate from FRED (DFF); FOMC calendar and latest dot plot from federalreserve.gov. Without futures data it stops rather than guessing.
- **Example:** "What's priced for the December FOMC and through 2027, versus the dots?"

### Statement Delta (Chat)
- **Give it:** the meeting date. It fetches the new and previous statements; paste them if it can't reach the site.
- **Data:** federalreserve.gov statements; optional pricing from Fed Priced.
- **Example:** "Statement delta for today's FOMC versus October."

### Fedspeak Score (Chat)
- **Give it:** the speaker and a link to, or text of, the speech or interview; ideally their last 1-2 speeches for comparison.
- **Data:** federalreserve.gov or the regional Fed's website. News summaries are flagged as second-hand.
- **Example:** "Score Waller's speech today. Is it a shift from his last one?"

### FOMC Reaction (Chat + Claude Code)
- **Give it:** the meeting date and, if you made one, the FOMC Preview to score.
- **Data:** fed funds futures (pricing before and after); FRED yields (DGS2, DGS10, DFII10, T10YIE); NY Fed ACM term premium (Kim-Wright as a secondary check). Builds on the Study 4 code in useless-data if available.
- **Example:** "FOMC reaction for 9 Dec. Was it a surprise, and was the 10y move path or term premium?"

### Reaction Function (Chat + Claude Code)
- **Give it:** the window (default from 1990), which inflation measure to prefer (core PCE by default), and the question ("behind the curve?").
- **Data:** FRED (fed funds, core PCE, core CPI, unemployment, CBO output gap or natural rate); ALFRED vintages for real-time checks; priced path from Fed Priced.
- **Example:** "Is the Fed behind the curve now? Show the Taylor-rule band versus the actual and priced rate."

### Data Surprise Map (Chat + Claude Code)
- **Give it:** which releases to include (default: CPI, core PCE, payrolls, unemployment, claims, retail sales, ISM) and the window.
- **Data:** actual releases from FRED or BLS/BEA; **consensus forecasts need a provider you have access to**, otherwise it uses a model-based proxy and labels it; 2y yield from FRED (DGS2).
- **Example:** "Which data moves the 2y most right now: CPI or payrolls? Rolling 3 years."

### FOMC Preview (Chat)
- **Give it:** the meeting date. Run it in the week before the meeting.
- **Data:** everything above: Fed Priced, recent Fedspeak, the rule band and the data map. It notes anything it couldn't get.
- **Example:** "Build an FOMC preview for 9 Dec with scenarios and conditional reads I can score afterwards."

### Data Release Brief (Chat)
- **Give it:** the release (CPI, PCE, payrolls, JOLTS, claims, GDP, retail sales, PPI, ISM) and, if you have it, the consensus number.
- **Data:** your own archived series first, then FRED series codes listed in the skill's release catalog, BLS or BEA. Consensus needs a provider you can access; otherwise it says it is missing and does not estimate it. Some FRED survey series (for example consumer sentiment) can lag or be withheld, and the skill flags that.
- **Example:** "CPI is out. Brief me: headline vs core vs supercore, the last 4 years, and what it means for the Fed."

## Suggested loop per meeting

1. Week before: `fomc-preview` (uses `fed-priced`, `fedspeak-score`, `reaction-function`, `data-surprise-map`)
2. 2:00 pm ET on the day: `statement-delta`
3. After the close: `fomc-reaction`, which scores the preview's conditional reads

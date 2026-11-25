# Fedwatchers Skills

Skills that cover the full FOMC cycle: what is priced, what is being said, what the data is doing, and how the market reacted. Verdicts use HAWKISH SURPRISE / IN LINE / DOVISH SURPRISE / MIXED with a confidence score, and every data stamp includes the time, because Fed pricing moves intraday. The house format is bundled inside each package as `references/output-format.md`.

## Quick reads (chat)

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Fed Priced](fed-priced.skill) | Meeting-by-meeting implied path and probabilities from futures, versus the dot plot. | Chat |
| [Statement Delta](statement-delta.skill) | Redline of the new FOMC statement versus the last, scored hawkish or dovish against pricing. | Chat |
| [Fedspeak Score](fedspeak-score.skill) | Role-weighted hawk-dove score for a Fed speech, focused on shifts from the speaker's own prior stance. | Chat (also a Discord bot post) |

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

## Suggested loop per meeting

1. Week before: `fomc-preview` (uses `fed-priced`, `fedspeak-score`, `reaction-function`, `data-surprise-map`)
2. 2:00 pm ET on the day: `statement-delta`
3. After the close: `fomc-reaction`, which scores the preview's conditional reads

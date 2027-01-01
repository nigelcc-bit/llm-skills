# Grok Bot Roster

Shared skills and the operating map for the Grok bot team: **9** specialists plus Chief of Staff Belle. Each specialist also uses skills from the other six folders. The shared base layer sits under every bot.

## Roster

| Bot | Job | Skills from this repo |
| --- | --- | --- |
| Belle | Chief of Staff. Opens projects, runs the weekly self-improvement loop, and holds the human gate. | Shared base layer, plus `skill-bakeoff`, `evolve-gate`, `harness-audit` |
| Nami | Stocks and catalysts | `earnings-breakdown`, `breadth-internals`, `dcf-deep-dive`, `stock-screener`, `debate-desk` |
| Iris | Fed and US macro | `fed-priced`, `fomc-preview`, `data-release-brief`, `reaction-function`, `debate-desk` |
| Leia | Policy and global | `policy-constraints`, `ripple-map`, `scenario-signposts`, `debate-desk` |
| Alice | Crypto and maths | `pattern-finder`, `selection-haircut`, `small-sample-truth`, `empirical-research` |
| Bulma | AI and data science | `chart-pack`, `skill-bakeoff`, `sim-check`, `evolve-gate`, `paper-explainer` |
| Robin | Evidence audit | `small-sample-truth`, `tail-audit`, `abstain-check`, `odds-anchor` |
| Vera | Red-team critic | `incentive-map`, `beauty-contest`, `llm-council`, `flip-check` |
| Wren | Records and digests | `status-report`, `summary-one-paragraph` |
| Ani | Daily ops | `plain-meaning` |

Robin checks evidence. Vera attacks drafts. They stay separate.

## Shared base layer (every bot)

| Skill | Purpose | Works in |
| --- | --- | --- |
| [Octopus Principles](octopus-principles.skill) | Durable tradeoffs, claim labels, and hard lines before a routine choice is escalated. | Chat |
| [Octopus Goals](octopus-goals.skill) | How success is measured for bots, routines, and research repos over a full week. | Chat |
| [Empirical Research](empirical-research.skill) | Pre-check a new study, bot, skill, or routine against principles, goals, and real data access. | Chat |
| [Octopus Team](octopus-team.skill) | Roles, folder layout, execution order, labels, and handoff rules for any multi-bot project Belle opens. | Chat |

Also attach [Debate Desk](debate-desk.skill) where a specialist needs a live X debate scan: Nami, Iris, and Leia.

## External companions (pstack)

These six third-party skills from Lauren Tan's [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) are credited here and are not stored as `.skill` files in this repo:

- [`bro`](https://github.com/cursor/plugins/tree/main/pstack/skills/bro): restate the last message in plain human language.
- [`unslop`](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop): cut AI tells from writing.
- [`correct`](https://github.com/cursor/plugins/tree/main/pstack/skills/correct): find repeating mistakes and make each one harder to repeat.
- [`no-prose`](https://github.com/cursor/plugins/tree/main/pstack/skills/no-prose): replace enforceable prose rules with code, types, lints, or tests.
- [`ketchup`](https://github.com/cursor/plugins/tree/main/pstack/skills/ketchup): catch the user up on what changed, in `bro` voice.
- [`sharpen`](https://github.com/cursor/plugins/tree/main/pstack/skills/sharpen): make a task deeper, then rewrite the prompt.

## Belle's weekly self-improvement loop

1. **Run and Correct.** The bots do the week's work. Mistakes are logged with the run that produced them.
2. **Weekly Scan.** Look for **2+** repeated mistakes, or skills that have gone stale.
3. **Fix Hierarchy.** Make at most **3** fixes. Structural and skill fixes come before extra prompt text.
4. **Human Gate.** Nothing is merged, published, or added as a routine without the user's yes.
5. **Compound.** A fix that survives the gate is written back to the shared library so the next week starts from it.

## How to use each skill

### Octopus Team (Chat)
- **Give it:** the project Belle is opening, and which specialists are on it.
- **Data:** the project folder only. Each bot writes its own file.
- **Example:** "Belle, open a project on this week's CPI print. Use octopus-team."

### Octopus Principles (Chat)
- **Give it:** the choice or draft that needs a hard-line check.
- **Data:** none beyond the draft and the claimed sources.
- **Example:** "Check this Iris note against octopus-principles before it goes out."

### Octopus Goals (Chat)
- **Give it:** a bot, routine, or repo to score, over a full week if possible.
- **Data:** the week's posts, usage, and whether the user actually used the output.
- **Example:** "Score last week's roster against octopus-goals. Which seat should be cut?"

### Empirical Research (Chat)
- **Give it:** the proposed study, bot, skill, or routine.
- **Data:** existing public findings and a named primary source you can actually fetch.
- **Example:** "Empirical-research pre-check: should we add a daily X scan for Leia?"

### Debate Desk (Chat)
- **Give it:** one topic (A La Carte) or a request for the broad scan (Buffet).
- **Data:** public X posts from the curated analyst list, labelled VERIFIED, RELAYED, or CHATTER.
- **Example:** "Debate desk, A La Carte: what are independent analysts arguing about NVDA into earnings?"

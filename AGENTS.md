# AGENTS.md: llm-skills

Reusable Claude skills, stored as `.skill` files (zips containing `SKILL.md` plus `references/`), grouped by category. These are the methods the research repos are built with.

## Where this repo sits

Part of Nigel's research stack. **Map of every repo and how they connect: [ATLAS.md](https://github.com/nigelcc-bit/octopus-brain/blob/main/ATLAS.md).**

- **Used by:** studies in [useless-data](https://github.com/nigelcc-bit/useless-data) and [fed-watchers](https://github.com/nigelcc-bit/fed-watchers).

## Start here

`README.md` (tables of every skill, with a "Works in" column), then the category README.

## Layout

| Path | What |
|---|---|
| `general-purpose/` | Question, discussion, council and summary skills |
| `finance-business/` | Executive lenses, investor views, deals and estimates, stock and indicator research, research notes |
| `quant-research/` | Statistical method skills (fat tails, small samples, selection, regimes) |
| `fedwatchers/` | Fed-watcher set (priced path, Fedspeak, reaction function, FOMC preview and reaction) |
| `qualitative-frameworks/` | Game theory, reflexivity, cycle stage and similar lenses |
| `agent-quality/` | Checks on LLM and agent outputs (verdict flips, overthinking, abstention, simulation robustness), agent-evolution gates (harness audit, evolve gate) and skill bakeoffs |
| `grokbot-roster/` | Shared Grok bot skills (team rules, principles, goals, empirical pre-check, debate desk) and the specialist roster |


## Rules for agents

- Work on a branch and open a PR. Never push to `main`. Merge with a merge commit, not squash.
- This repo is **public**: no secrets, API keys, licensed raw data (Financial Datasets, FactSet, Bloomberg) or private-repo contents.
- Never invent numbers. Every number in a finding is copied from its source file.
- Style: verdict first, numbers in bold, no em dashes, no emojis.
- Cite real authors, titles and chapters, never internal textbook ids. Every new skill gets a row in the root README and its category README.

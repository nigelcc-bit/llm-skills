# Qualitative Frameworks

Reasoning frameworks for markets and economics: game theory, feedback loops, expectations, incentives, cycles, policy limits, knock-on effects and scenarios. They work in chat and need no code. Each one keeps the house discipline: verdict first, facts kept separate from interpretation, dated evidence, signposts that could prove the reading wrong, and a pointer to a quantitative test where one exists. The format is bundled inside each package as `references/output-format.md`.

| Skill | What it answers | Framework map | Works in |
| --- | --- | --- | --- |
| [Game Theory Lens](game-theory-lens.skill) | What will the players do, who blinks first, and what changes the equilibrium? | Payoff table | Chat |
| [Reflexivity Loop](reflexivity-loop.skill) | Is a price move changing the fundamentals it reflects, and what breaks the loop? | Loop diagram | Chat |
| [Beauty Contest](beauty-contest.skill) | Is the view already priced, and who has to be wrong for it to pay? | Belief ladder | Chat |
| [Incentive Map](incentive-map.skill) | What do incentives predict each actor will do, versus what they say? | Incentive table | Chat |
| [Cycle Stage](cycle-stage.skill) | Where is this market or theme in its boom-bust cycle? | Stage checklist | Chat |
| [Policy Constraints](policy-constraints.skill) | What can policymakers realistically do, and is it priced? | Feasibility table | Chat |
| [Ripple Map](ripple-map.skill) | What are the second and third-order effects of a shock, and who pays? | Effects tree | Chat |
| [Scenario Signposts](scenario-signposts.skill) | Which scenarios are possible, how likely, and what to watch to know which is unfolding? | Scenario table | Chat (doc for a full watchlist) |

## How they connect

- **Start with** Beauty Contest or Scenario Signposts to frame what is priced and what could happen.
- **Explain behaviour** with Game Theory Lens, Incentive Map and Policy Constraints.
- **Explain dynamics** with Reflexivity Loop, Cycle Stage and Ripple Map.
- **Test it:** each output names a quantitative follow-up from quant-research or fedwatchers (e.g. small-sample-truth for base rates, regime-read for a cycle call).
- **Company-level questions** go to the finance-business lenses (CEO, CFO, CIO); these frameworks cover markets, sectors, economies and policy.

## How to use each skill

Each entry lists what to give the skill, where the evidence comes from, and an example request.

### Game Theory Lens (Chat)
- **Give it:** the situation, the 2-4 main players, and the question ("who backs down?", "will the price war continue?").
- **Evidence:** news, company statements, cost data, official announcements. It separates sourced facts from assumptions about payoffs.
- **Example:** "Game theory lens on the hyperscaler AI capex race. Is it a prisoner's dilemma, and what would make one of them cut first?"

### Reflexivity Loop (Chat)
- **Give it:** the asset or theme and the loop you suspect (or ask it to find one).
- **Evidence:** issuance and funding data, capex guidance, margin and leverage data, flows. Each link is graded by its evidence.
- **Example:** "Map the reflexive loop between AI stock prices, equity-funded capex and supplier earnings. Is it still reinforcing?"

### Beauty Contest (Chat)
- **Give it:** your view in one sentence and the asset (a stock, sector, rate or currency).
- **Evidence:** consensus estimates, valuation versus history, options-implied moves, short interest, fund positioning, surveys.
- **Example:** "I think rate cuts in 2027 will be smaller than expected. Is that already priced, and who has to be wrong?"

### Incentive Map (Chat)
- **Give it:** the situation and the actors you think matter; it will add any you missed.
- **Evidence:** proxy statements (executive pay), fund mandates, legal mandates of agencies, election calendars.
- **Example:** "Incentive map for private credit marks: managers, LPs, auditors and regulators. Who wants marks to stay high?"

### Cycle Stage (Chat)
- **Give it:** the market or theme, defined narrowly (e.g. "US AI infrastructure equities", not "tech").
- **Evidence:** valuations, issuance (IPOs, debt), leverage, credit spreads, breadth, insider selling, media coverage.
- **Example:** "Cycle stage for US AI infrastructure stocks after the November selloff. Boom, euphoria or distress?"

### Policy Constraints (Chat)
- **Give it:** the authority (e.g. Fed, Treasury, Bank of Japan, a government) and the shock or goal.
- **Evidence:** official mandates and laws, debt and deficit figures, reserves, election dates, past behaviour. Facts are dated and sourced.
- **Example:** "What can the Bank of Japan realistically do if the yen weakens sharply, and what is priced?"

### Ripple Map (Chat)
- **Give it:** the shock (size, timing, duration) and optionally a sector or stock you care about.
- **Evidence:** supply-chain and customer data, trade data, company disclosures of exposure.
- **Example:** "Ripple map of a 25% tariff on semiconductor imports. Which US stocks are hit or helped beyond the obvious?"

### Scenario Signposts (Chat)
- **Give it:** a precise, time-bound question.
- **Evidence:** base rates (historical frequencies), current indicators and the release calendar. Signposts come with thresholds and dates.
- **Example:** "Scenarios for a US recession by end-2027, with signposts and checkpoints I can track monthly."

## Sources

Books:
- Bastiat, F. "What Is Seen and What Is Not Seen" (1850).
- Dixit, A. and Nalebuff, B. *Thinking Strategically*. Norton, 1991.
- Keynes, J. M. *The General Theory of Employment, Interest and Money*. 1936, Ch12.
- Kindleberger, C. *Manias, Panics, and Crashes*. 1978.
- Marks, H. *The Most Important Thing*. Columbia University Press, 2011.
- Minsky, H. *Stabilizing an Unstable Economy*. 1986.
- Perez, C. *Technological Revolutions and Financial Capital*. 2002.
- Russell, S. and Norvig, P. *Artificial Intelligence: A Modern Approach*, 3rd ed. 2010, Ch13 and Ch17.
- Schelling, T. *The Strategy of Conflict*. Harvard University Press, 1960.
- Shiller, R. *Narrative Economics*. Princeton University Press, 2019.
- Soros, G. *The Alchemy of Finance*. 1987.
- Steinhardt, M. *No Bull*. 2001.
- Tetlock, P. and Gardner, D. *Superforecasting*. 2015.

Papers:
- Acemoglu, D., Carvalho, V., Ozdaglar, A. and Tahbaz-Salehi, A. (2012). The Network Origins of Aggregate Fluctuations. *Econometrica*.
- Barro, R. and Gordon, D. (1983). Rules, Discretion and Reputation in a Model of Monetary Policy. *Journal of Monetary Economics*.
- Brier, G. (1950). Verification of Forecasts Expressed in Terms of Probability. *Monthly Weather Review*.
- Brunnermeier, M. and Pedersen, L. (2009). Market Liquidity and Funding Liquidity. *Review of Financial Studies*.
- Diamond, D. and Dybvig, P. (1983). Bank Runs, Deposit Insurance, and Liquidity. *Journal of Political Economy*.
- Goodhart, C. (1975). Problems of Monetary Management: The UK Experience.
- Jensen, M. and Meckling, W. (1976). Theory of the Firm: Managerial Behavior, Agency Costs and Ownership Structure. *Journal of Financial Economics*.
- Kydland, F. and Prescott, E. (1977). Rules Rather than Discretion. *Journal of Political Economy*.
- Lucas, R. (1976). Econometric Policy Evaluation: A Critique. *Carnegie-Rochester Conference Series on Public Policy*.
- Obstfeld, M., Shambaugh, J. and Taylor, A. (2005). The Trilemma in History. *Review of Economics and Statistics*.
- Schoemaker, P. (1995). Scenario Planning: A Tool for Strategic Thinking. *Sloan Management Review*.

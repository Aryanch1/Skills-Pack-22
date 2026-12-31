---
name: Event Contract Fee And Payout Math Planner
description: "Works out event contract math before any trade: price, payout, fees, break even probability, and maximum loss in plain numbers. Trigger with /event-contract-fee-and-payout-math-planner, or in plain words such as use Event Contract Fee And Payout Math Planner for this. Help trigger: /event-contract-fee-and-payout-math-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Event Contract Fee And Payout Math Planner

Author: Aryanmouli Cherupalli

Theme: Prediction Markets and Event Contract Literacy 2027

Works out event contract math before any trade: price, payout, fees, break even probability, and maximum loss in plain numbers.

## How to trigger this skill

**Command style**

- `/event-contract-fee-and-payout-math-planner`
- `/event-contract-fee-and-payout-math-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Event Contract Fee And Payout Math Planner for this"
- "Works out event contract math before any trade: price, payout, fees, break even probability, and maximum loss in plain numbers."
- "Run /event-contract-fee-and-payout-math-planner on my details"

**Help style** - hear what this skill does without running it:

- `/event-contract-fee-and-payout-math-planner help`
- "What does /event-contract-fee-and-payout-math-planner do?"
- "What does this skill do?"
- "Explain the Event Contract Fee And Payout Math Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. contract price
2. payout if correct
3. fees charged

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compute profit if right and loss if wrong, arithmetic shown.
2. Find break even probability including fees.
3. State maximum loss as a share of the user stated budget.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
EVENT CONTRACT FEE AND PAYOUT MATH PLANNER RESULT
Profit and loss math: <...>
Break even probability: <...>
Maximum loss: <...>
Budget share: <...>
```

## Honesty rules

- Never present event contracts as income or investment; maximum loss is the full amount paid and must be stated first.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Contract price 40 cents, payout 1 dollar, fee 2 cents per contract, budget 100, considering 50 contracts.

Output:

```
EVENT CONTRACT FEE AND PAYOUT MATH PLANNER RESULT
Profit and loss math: Cost 50 times 42 cents equals 21 dollars. Payout if right 50, profit 29. Loss if wrong 21.
Break even probability: Break even probability 42 percent including fees.
Maximum loss: Maximum loss 21 dollars, stated before any upside.
Budget share: 21 dollars is 21 percent of the 100 budget; size flagged as large.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

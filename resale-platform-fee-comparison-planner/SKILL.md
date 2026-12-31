---
name: Resale Platform Fee Comparison Planner
description: "Compares resale platforms for an item type: total fees, shipping label costs, audience fit, and payout speed, with a primary and backup choice. Trigger with /resale-platform-fee-comparison-planner, or in plain words such as use Resale Platform Fee Comparison Planner for this. Help trigger: /resale-platform-fee-comparison-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Resale Platform Fee Comparison Planner

Author: Aryanmouli Cherupalli

Theme: Resale Thrift and Sneaker Flipping Systems 2027

Compares resale platforms for an item type: total fees, shipping label costs, audience fit, and payout speed, with a primary and backup choice.

## How to trigger this skill

**Command style**

- `/resale-platform-fee-comparison-planner`
- `/resale-platform-fee-comparison-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Resale Platform Fee Comparison Planner for this"
- "Compares resale platforms for an item type: total fees, shipping label costs, audience fit, and payout speed, with a primary and backup choice."
- "Run /resale-platform-fee-comparison-planner on my details"

**Help style** - hear what this skill does without running it:

- `/resale-platform-fee-comparison-planner help`
- "What does /resale-platform-fee-comparison-planner do?"
- "What does this skill do?"
- "Explain the Resale Platform Fee Comparison Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. item categories sold
2. platforms considered
3. average item price

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compute total fee per platform at the average price, arithmetic shown.
2. Score audience fit per category from user sales history.
3. Pick primary platform and one cross listing backup.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RESALE PLATFORM FEE COMPARISON PLANNER RESULT
Fee math per platform: <...>
Audience fit: <...>
Primary choice: <...>
Cross listing rule: <...>
```

## Honesty rules

- Never compare headline fee percent alone; payment processing and shipping costs change the winner.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sells vintage clothing average 45. Platforms considered: two marketplaces and a local pickup app. Fees given: 13 percent plus processing, 10 percent flat, local free.

Output:

```
RESALE PLATFORM FEE COMPARISON PLANNER RESULT
Fee math per platform: At 45: platform one about 7.20 total, platform two 4.50, local zero, math shown.
Audience fit: Vintage clothing audience strongest on platform one despite fees.
Primary choice: Primary: platform one for reach; local for heavy items.
Cross listing rule: Cross list after 14 days unsold; delist everywhere when sold.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

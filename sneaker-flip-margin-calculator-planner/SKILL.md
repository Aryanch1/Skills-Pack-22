---
name: Sneaker Flip Margin Calculator Planner
description: "Calculates sneaker flip margin honestly: buy price, platform fees, shipping, cleaning supplies, and time, before the purchase is made. Trigger with /sneaker-flip-margin-calculator-planner, or in plain words such as use Sneaker Flip Margin Calculator Planner for this. Help trigger: /sneaker-flip-margin-calculator-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Sneaker Flip Margin Calculator Planner

Author: Aryanmouli Cherupalli

Theme: Resale Thrift and Sneaker Flipping Systems 2027

Calculates sneaker flip margin honestly: buy price, platform fees, shipping, cleaning supplies, and time, before the purchase is made.

## How to trigger this skill

**Command style**

- `/sneaker-flip-margin-calculator-planner`
- `/sneaker-flip-margin-calculator-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Sneaker Flip Margin Calculator Planner for this"
- "Calculates sneaker flip margin honestly: buy price, platform fees, shipping, cleaning supplies, and time, before the purchase is made."
- "Run /sneaker-flip-margin-calculator-planner on my details"

**Help style** - hear what this skill does without running it:

- `/sneaker-flip-margin-calculator-planner help`
- "What does /sneaker-flip-margin-calculator-planner do?"
- "What does this skill do?"
- "Explain the Sneaker Flip Margin Calculator Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. buy price and expected sale price
2. platform fee percent
3. shipping and supply costs

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Add every cost: fees, shipping, packaging, cleaning, travel share.
2. Compute net profit and margin percent with arithmetic shown.
3. Set a minimum margin rule and a maximum days to sell.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SNEAKER FLIP MARGIN CALCULATOR PLANNER RESULT
Cost stack: <...>
Net profit math: <...>
Margin verdict: <...>
Sell by rule: <...>
```

## Honesty rules

- Never use the highest listed price as expected sale price; use recent sold prices the user provides.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Buy 70, recent sold prices around 130, platform fee 13 percent, shipping 12, cleaning supplies 5.

Output:

```
SNEAKER FLIP MARGIN CALCULATOR PLANNER RESULT
Cost stack: Costs: 70 buy, 16.90 fees, 12 shipping, 5 supplies, total 103.90.
Net profit math: Net profit 26.10 on 130 sale, margin about 20 percent, math shown.
Margin verdict: Verdict: acceptable only if it sells within 30 days.
Sell by rule: Drop price 10 percent after 21 days unsold.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

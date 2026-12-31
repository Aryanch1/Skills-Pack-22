---
name: Prediction Market Liquidity Read Planner
description: "Reads prediction market liquidity before trusting a price: spread, depth, volume, and how much one trade moves the number. Trigger with /prediction-market-liquidity-read-planner, or in plain words such as use Prediction Market Liquidity Read Planner for this. Help trigger: /prediction-market-liquidity-read-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Prediction Market Liquidity Read Planner

Author: Aryanmouli Cherupalli

Theme: Prediction Markets and Event Contract Literacy 2027

Reads prediction market liquidity before trusting a price: spread, depth, volume, and how much one trade moves the number.

## How to trigger this skill

**Command style**

- `/prediction-market-liquidity-read-planner`
- `/prediction-market-liquidity-read-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Prediction Market Liquidity Read Planner for this"
- "Reads prediction market liquidity before trusting a price: spread, depth, volume, and how much one trade moves the number."
- "Run /prediction-market-liquidity-read-planner on my details"

**Help style** - hear what this skill does without running it:

- `/prediction-market-liquidity-read-planner help`
- "What does /prediction-market-liquidity-read-planner do?"
- "What does this skill do?"
- "Explain the Prediction Market Liquidity Read Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. market price shown
2. bid ask spread
3. volume and depth notes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Measure spread width as a trust signal.
2. Check depth: how much size sits near the price.
3. Decide whether the price is informative or noise.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PREDICTION MARKET LIQUIDITY READ PLANNER RESULT
Spread reading: <...>
Depth reading: <...>
Price trust verdict: <...>
Size caution: <...>
```

## Honesty rules

- Never quote a thin market price as the crowd view; low liquidity means one trader can paint the number.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Price 62 percent, spread 58 to 66, volume low, depth thin near price.

Output:

```
PREDICTION MARKET LIQUIDITY READ PLANNER RESULT
Spread reading: Spread 8 points wide signals low trust.
Depth reading: Thin depth means small trades move the price several points.
Price trust verdict: Verdict: price is weak evidence, treat as rough guess.
Size caution: Any position sized tiny or skipped until liquidity improves.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

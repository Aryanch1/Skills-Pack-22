---
name: Prediction Market Risk Limit Planner
description: "Sets personal risk limits for prediction markets: total budget treated as entertainment cost, per event cap, and stop rules written in advance. Trigger with /prediction-market-risk-limit-planner, or in plain words such as use Prediction Market Risk Limit Planner for this. Help trigger: /prediction-market-risk-limit-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Prediction Market Risk Limit Planner

Author: Aryanmouli Cherupalli

Theme: Prediction Markets and Event Contract Literacy 2027

Sets personal risk limits for prediction markets: total budget treated as entertainment cost, per event cap, and stop rules written in advance.

## How to trigger this skill

**Command style**

- `/prediction-market-risk-limit-planner`
- `/prediction-market-risk-limit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Prediction Market Risk Limit Planner for this"
- "Sets personal risk limits for prediction markets: total budget treated as entertainment cost, per event cap, and stop rules written in advance."
- "Run /prediction-market-risk-limit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/prediction-market-risk-limit-planner help`
- "What does /prediction-market-risk-limit-planner do?"
- "What does this skill do?"
- "Explain the Prediction Market Risk Limit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. monthly entertainment budget
2. events of interest
3. past losses if any

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set total monthly cap as money that can be fully lost.
2. Set per event cap as a small share of the total.
3. Write stop rules: loss limit, time limit, no chasing.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PREDICTION MARKET RISK LIMIT PLANNER RESULT
Monthly cap: <...>
Per event cap: <...>
Stop rules: <...>
Review rhythm: <...>
```

## Honesty rules

- Never frame prediction market spending as investing or income; limits treat it as paid entertainment with likely loss.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Entertainment budget 200 monthly, interested in elections and sports, lost 150 last month chasing.

Output:

```
PREDICTION MARKET RISK LIMIT PLANNER RESULT
Monthly cap: Monthly cap set at 100, half the entertainment budget, given last month loss.
Per event cap: Per event cap 10, one tenth of monthly cap.
Stop rules: Stop rules: stop at cap, no doubling after losses, no trades after midnight.
Review rhythm: Monthly review of spend versus entertainment value received.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

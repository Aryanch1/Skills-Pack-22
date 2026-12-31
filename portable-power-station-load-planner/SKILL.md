---
name: Portable Power Station Load Planner
description: "Plans portable power station use for outages or camping: device wattages, runtime math, solar recharge input, and priority order. Trigger with /portable-power-station-load-planner, or in plain words such as use Portable Power Station Load Planner for this. Help trigger: /portable-power-station-load-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Portable Power Station Load Planner

Author: Aryanmouli Cherupalli

Theme: Solar Battery and Home Energy Independence 2027

Plans portable power station use for outages or camping: device wattages, runtime math, solar recharge input, and priority order.

## How to trigger this skill

**Command style**

- `/portable-power-station-load-planner`
- `/portable-power-station-load-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Portable Power Station Load Planner for this"
- "Plans portable power station use for outages or camping: device wattages, runtime math, solar recharge input, and priority order."
- "Run /portable-power-station-load-planner on my details"

**Help style** - hear what this skill does without running it:

- `/portable-power-station-load-planner help`
- "What does /portable-power-station-load-planner do?"
- "What does this skill do?"
- "Explain the Portable Power Station Load Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. power station capacity
2. devices to run with watts
3. solar panel wattage if any

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compute runtime per device combination, arithmetic shown.
2. Rank devices by priority when capacity is limited.
3. Estimate solar recharge time under stated sun conditions.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PORTABLE POWER STATION LOAD PLANNER RESULT
Runtime table: <...>
Priority order: <...>
Recharge estimate: <...>
Load shedding rule: <...>
```

## Honesty rules

- Never run medical devices or heaters beyond rated capacity, and never charge from unsafe improvised sources.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Station 1000 Wh, devices: fridge 100W average, lights 40W, laptop 60W, solar panel 200W.

Output:

```
PORTABLE POWER STATION LOAD PLANNER RESULT
Runtime table: Fridge plus lights about 7 hours; adding laptop cuts to about 5, math shown.
Priority order: Priority: fridge first, lights second, laptop last.
Recharge estimate: 200W panel recharges roughly 600 to 800 Wh on a good sun day, estimate labeled.
Load shedding rule: Shed laptop first when battery passes half.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

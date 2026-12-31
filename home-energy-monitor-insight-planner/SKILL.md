---
name: Home Energy Monitor Insight Planner
description: "Turns home energy monitor data into actions: always on load, biggest circuits, usage spikes, and one change per week. Trigger with /home-energy-monitor-insight-planner, or in plain words such as use Home Energy Monitor Insight Planner for this. Help trigger: /home-energy-monitor-insight-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Home Energy Monitor Insight Planner

Author: Aryanmouli Cherupalli

Theme: Solar Battery and Home Energy Independence 2027

Turns home energy monitor data into actions: always on load, biggest circuits, usage spikes, and one change per week.

## How to trigger this skill

**Command style**

- `/home-energy-monitor-insight-planner`
- `/home-energy-monitor-insight-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Home Energy Monitor Insight Planner for this"
- "Turns home energy monitor data into actions: always on load, biggest circuits, usage spikes, and one change per week."
- "Run /home-energy-monitor-insight-planner on my details"

**Help style** - hear what this skill does without running it:

- `/home-energy-monitor-insight-planner help`
- "What does /home-energy-monitor-insight-planner do?"
- "What does this skill do?"
- "Explain the Home Energy Monitor Insight Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. monitor readings by circuit
2. always on wattage
3. bill total

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Identify always on load and its monthly cost, arithmetic shown.
2. Rank circuits by weekly energy use.
3. Pick one reduction action with expected effect labeled estimate.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOME ENERGY MONITOR INSIGHT PLANNER RESULT
Always on cost: <...>
Circuit ranking: <...>
One action: <...>
Measure again date: <...>
```

## Honesty rules

- Never claim exact savings from monitor data alone; verify on the next bill.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Always on load 400W, top circuits: HVAC, water heater, pool pump. Bill 220 monthly.

Output:

```
HOME ENERGY MONITOR INSIGHT PLANNER RESULT
Always on cost: 400W always on equals about 288 kWh monthly, major bill share, math shown.
Circuit ranking: Ranking: HVAC first, pool pump second, water heater third.
One action: Action: pool pump timer cut 2 hours daily, effect estimated.
Measure again date: Measure again after two weeks and compare.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

---
name: Solar Panel Cleaning Maintenance Planner
description: "Plans solar panel maintenance: soiling signs, safe cleaning methods, production monitoring, and when to hire professionals. Trigger with /solar-panel-cleaning-maintenance-planner, or in plain words such as use Solar Panel Cleaning Maintenance Planner for this. Help trigger: /solar-panel-cleaning-maintenance-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Solar Panel Cleaning Maintenance Planner

Author: Aryanmouli Cherupalli

Theme: Solar Battery and Home Energy Independence 2027

Plans solar panel maintenance: soiling signs, safe cleaning methods, production monitoring, and when to hire professionals.

## How to trigger this skill

**Command style**

- `/solar-panel-cleaning-maintenance-planner`
- `/solar-panel-cleaning-maintenance-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Solar Panel Cleaning Maintenance Planner for this"
- "Plans solar panel maintenance: soiling signs, safe cleaning methods, production monitoring, and when to hire professionals."
- "Run /solar-panel-cleaning-maintenance-planner on my details"

**Help style** - hear what this skill does without running it:

- `/solar-panel-cleaning-maintenance-planner help`
- "What does /solar-panel-cleaning-maintenance-planner do?"
- "What does this skill do?"
- "Explain the Solar Panel Cleaning Maintenance Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. panel location and tilt
2. dust, pollen, or snow conditions
3. production trend notes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Check production trend for soiling losses before cleaning.
2. Choose safe cleaning method: water, soft brush, no pressure washer.
3. Set inspection rhythm for cracks, wiring, and critter damage.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SOLAR PANEL CLEANING MAINTENANCE PLANNER RESULT
Soiling verdict: <...>
Cleaning method: <...>
Inspection rhythm: <...>
Hire out triggers: <...>
```

## Honesty rules

- Never climb a steep or wet roof to clean panels; ground level or professional cleaning only where roof access is unsafe.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Ground mount panels low tilt, dusty area, production down about 8 percent over two months, no rain.

Output:

```
SOLAR PANEL CLEANING MAINTENANCE PLANNER RESULT
Soiling verdict: Production drop consistent with dust soiling, estimate labeled.
Cleaning method: Clean early morning with water and soft brush from ground level.
Inspection rhythm: Inspect wiring and mounts every six months.
Hire out triggers: Hire out if damage, wasp nests, or electrical faults appear.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

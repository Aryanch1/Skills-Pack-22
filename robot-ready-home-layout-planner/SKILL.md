---
name: Robot Ready Home Layout Planner
description: "Prepares a home layout for a mobile robot: clear paths, charging spot, door thresholds, and fragile zones to keep robot free. Trigger with /robot-ready-home-layout-planner, or in plain words such as use Robot Ready Home Layout Planner for this. Help trigger: /robot-ready-home-layout-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Robot Ready Home Layout Planner

Author: Aryanmouli Cherupalli

Theme: Humanoid and Home Robot Readiness 2027

Prepares a home layout for a mobile robot: clear paths, charging spot, door thresholds, and fragile zones to keep robot free.

## How to trigger this skill

**Command style**

- `/robot-ready-home-layout-planner`
- `/robot-ready-home-layout-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Robot Ready Home Layout Planner for this"
- "Prepares a home layout for a mobile robot: clear paths, charging spot, door thresholds, and fragile zones to keep robot free."
- "Run /robot-ready-home-layout-planner on my details"

**Help style** - hear what this skill does without running it:

- `/robot-ready-home-layout-planner help`
- "What does /robot-ready-home-layout-planner do?"
- "What does this skill do?"
- "Explain the Robot Ready Home Layout Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. floor plan description
2. door and threshold notes
3. fragile or cluttered zones

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map robot paths between main rooms and mark blockers.
2. Choose a charging spot with outlet access and low traffic.
3. Set no go zones for fragile items and pet areas.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ROBOT READY HOME LAYOUT PLANNER RESULT
Path map: <...>
Charging spot: <...>
No go zones: <...>
Layout changes: <...>
```

## Honesty rules

- Never suggest removing safety gates or pet barriers to help a robot pass.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: One floor apartment, narrow hallway, raised bathroom threshold, cat with litter box in laundry corner.

Output:

```
ROBOT READY HOME LAYOUT PLANNER RESULT
Path map: Paths clear except hallway storage boxes flagged to move.
Charging spot: Charging spot: living room corner near outlet, away from cat paths.
No go zones: No go: litter corner and bathroom threshold zone.
Layout changes: Changes: move hallway boxes, add cable covers, keep cat gate.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

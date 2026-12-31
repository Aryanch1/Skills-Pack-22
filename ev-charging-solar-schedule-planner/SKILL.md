---
name: EV Charging Solar Schedule Planner
description: "Schedules EV charging around solar production and time of use rates: midday solar charging, overnight cheap windows, and departure needs. Trigger with /ev-charging-solar-schedule-planner, or in plain words such as use EV Charging Solar Schedule Planner for this. Help trigger: /ev-charging-solar-schedule-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# EV Charging Solar Schedule Planner

Author: Aryanmouli Cherupalli

Theme: Solar Battery and Home Energy Independence 2027

Schedules EV charging around solar production and time of use rates: midday solar charging, overnight cheap windows, and departure needs.

## How to trigger this skill

**Command style**

- `/ev-charging-solar-schedule-planner`
- `/ev-charging-solar-schedule-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use EV Charging Solar Schedule Planner for this"
- "Schedules EV charging around solar production and time of use rates: midday solar charging, overnight cheap windows, and departure needs."
- "Run /ev-charging-solar-schedule-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ev-charging-solar-schedule-planner help`
- "What does /ev-charging-solar-schedule-planner do?"
- "What does this skill do?"
- "Explain the EV Charging Solar Schedule Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. EV battery size and daily miles
2. solar production pattern
3. rate windows given

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compute daily charging energy from miles driven, arithmetic shown.
2. Match charging windows to solar surplus or cheapest rates.
3. Set a minimum charge guarantee for unexpected trips.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
EV CHARGING SOLAR SCHEDULE PLANNER RESULT
Daily energy need: <...>
Charging windows: <...>
Minimum charge rule: <...>
Weekly pattern: <...>
```

## Honesty rules

- Never promise solar charging covers all driving without checking winter production and commute distance.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Drives 40 miles daily, EV uses about 0.3 kWh per mile, solar surplus midday, cheap rate after midnight.

Output:

```
EV CHARGING SOLAR SCHEDULE PLANNER RESULT
Daily energy need: Daily need about 12 kWh, math shown.
Charging windows: Weekday charge after midnight at cheap rate; weekend midday solar top up.
Minimum charge rule: Minimum 50 percent charge kept for unexpected trips.
Weekly pattern: Pattern reviewed when seasons change production.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

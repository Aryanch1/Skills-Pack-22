---
name: Home Battery Sizing Planner
description: "Sizes a home battery from essential loads during an outage: fridge, lights, medical devices, and hours of backup wanted. Trigger with /home-battery-sizing-planner, or in plain words such as use Home Battery Sizing Planner for this. Help trigger: /home-battery-sizing-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Home Battery Sizing Planner

Author: Aryanmouli Cherupalli

Theme: Solar Battery and Home Energy Independence 2027

Sizes a home battery from essential loads during an outage: fridge, lights, medical devices, and hours of backup wanted.

## How to trigger this skill

**Command style**

- `/home-battery-sizing-planner`
- `/home-battery-sizing-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Home Battery Sizing Planner for this"
- "Sizes a home battery from essential loads during an outage: fridge, lights, medical devices, and hours of backup wanted."
- "Run /home-battery-sizing-planner on my details"

**Help style** - hear what this skill does without running it:

- `/home-battery-sizing-planner help`
- "What does /home-battery-sizing-planner do?"
- "What does this skill do?"
- "Explain the Home Battery Sizing Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. essential loads list with watts
2. backup hours wanted
3. solar or generator present

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Total essential watts and daily energy need, arithmetic shown.
2. Convert to battery capacity with reserve margin.
3. Separate nice to have loads that drain backup fast.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOME BATTERY SIZING PLANNER RESULT
Essential load total: <...>
Capacity needed: <...>
Excluded loads: <...>
Runtime expectation: <...>
```

## Honesty rules

- Never size a battery for medical life support without professional guidance and a backup plan beyond one battery.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Essentials: fridge 150W average, lights 100W, router 20W, phone charging. Wants 12 hours backup. No medical devices.

Output:

```
HOME BATTERY SIZING PLANNER RESULT
Essential load total: Essential total about 300W average with cycling.
Capacity needed: 12 hours needs about 3.6 kWh usable; recommend 5 kWh class with reserve, math shown.
Excluded loads: Air conditioning and electric stove excluded from backup loads.
Runtime expectation: Runtime expectation stated as estimate depending on fridge cycling.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

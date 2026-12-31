---
name: Heat Pump And Solar Pairing Planner
description: "Plans pairing a heat pump with rooftop solar: heating load shift to electricity, winter production gap, and backup heat decisions. Trigger with /heat-pump-and-solar-pairing-planner, or in plain words such as use Heat Pump And Solar Pairing Planner for this. Help trigger: /heat-pump-and-solar-pairing-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Heat Pump And Solar Pairing Planner

Author: Aryanmouli Cherupalli

Theme: Solar Battery and Home Energy Independence 2027

Plans pairing a heat pump with rooftop solar: heating load shift to electricity, winter production gap, and backup heat decisions.

## How to trigger this skill

**Command style**

- `/heat-pump-and-solar-pairing-planner`
- `/heat-pump-and-solar-pairing-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Heat Pump And Solar Pairing Planner for this"
- "Plans pairing a heat pump with rooftop solar: heating load shift to electricity, winter production gap, and backup heat decisions."
- "Run /heat-pump-and-solar-pairing-planner on my details"

**Help style** - hear what this skill does without running it:

- `/heat-pump-and-solar-pairing-planner help`
- "What does /heat-pump-and-solar-pairing-planner do?"
- "What does this skill do?"
- "Explain the Heat Pump And Solar Pairing Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current heating system and cost
2. home size and insulation notes
3. solar size or plans

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Estimate added electricity from heat pump heating, labeled estimate.
2. Compare winter solar production to heating demand honestly.
3. Decide backup heat for coldest days and outage plan.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HEAT PUMP AND SOLAR PAIRING PLANNER RESULT
Added load estimate: <...>
Winter gap: <...>
Backup heat decision: <...>
Sequencing plan: <...>
```

## Honesty rules

- Never promise solar covers winter heating; production is lowest when heating need is highest, and that gap must be shown.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Gas furnace aging, home 1800 sq ft average insulation, solar planned 8 kW, cold winters.

Output:

```
HEAT PUMP AND SOLAR PAIRING PLANNER RESULT
Added load estimate: Heat pump adds significant winter electricity, estimate range given.
Winter gap: Winter solar covers only part of heating load; gap stated plainly.
Backup heat decision: Keep gas backup or dual fuel for coldest days.
Sequencing plan: Sequence: insulation first, heat pump second, solar sized after.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

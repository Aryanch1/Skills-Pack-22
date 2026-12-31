---
name: Drone Battery Fleet Rotation Planner
description: "Plans drone battery rotation across a job day: charge cycles, labeling, health tracking, and retirement rules for swollen or weak packs. Trigger with /drone-battery-fleet-rotation-planner, or in plain words such as use Drone Battery Fleet Rotation Planner for this. Help trigger: /drone-battery-fleet-rotation-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Drone Battery Fleet Rotation Planner

Author: Aryanmouli Cherupalli

Theme: Drone Services Business and Aerial Content 2027

Plans drone battery rotation across a job day: charge cycles, labeling, health tracking, and retirement rules for swollen or weak packs.

## How to trigger this skill

**Command style**

- `/drone-battery-fleet-rotation-planner`
- `/drone-battery-fleet-rotation-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Drone Battery Fleet Rotation Planner for this"
- "Plans drone battery rotation across a job day: charge cycles, labeling, health tracking, and retirement rules for swollen or weak packs."
- "Run /drone-battery-fleet-rotation-planner on my details"

**Help style** - hear what this skill does without running it:

- `/drone-battery-fleet-rotation-planner help`
- "What does /drone-battery-fleet-rotation-planner do?"
- "What does this skill do?"
- "Explain the Drone Battery Fleet Rotation Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. batteries owned with ages
2. flights planned per day
3. charger capacity

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Label batteries and rotate so cycles stay even.
2. Schedule charging so a fresh pack is always ready.
3. Set retirement rules for swelling, damage, or short flight times.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DRONE BATTERY FLEET ROTATION PLANNER RESULT
Rotation order: <...>
Charging schedule: <...>
Health log: <...>
Retirement rules: <...>
```

## Honesty rules

- Never advise flying a swollen or damaged battery; retire it and follow safe disposal guidance.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Six batteries, two older, 8 flights planned Saturday, dual charger.

Output:

```
DRONE BATTERY FLEET ROTATION PLANNER RESULT
Rotation order: Batteries labeled A to F, oldest two used first and watched.
Charging schedule: Dual charger keeps two charging while two fly and two rest.
Health log: Log cycles and flight minutes per pack after each job.
Retirement rules: Retire any pack with swelling or under 70 percent expected flight time.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

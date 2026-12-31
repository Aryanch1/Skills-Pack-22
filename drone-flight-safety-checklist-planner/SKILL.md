---
name: Drone Flight Safety Checklist Planner
description: "Builds a pre flight safety checklist for a drone job: airspace, weather, battery, site hazards, and abort rules decided before takeoff. Trigger with /drone-flight-safety-checklist-planner, or in plain words such as use Drone Flight Safety Checklist Planner for this. Help trigger: /drone-flight-safety-checklist-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Drone Flight Safety Checklist Planner

Author: Aryanmouli Cherupalli

Theme: Drone Services Business and Aerial Content 2027

Builds a pre flight safety checklist for a drone job: airspace, weather, battery, site hazards, and abort rules decided before takeoff.

## How to trigger this skill

**Command style**

- `/drone-flight-safety-checklist-planner`
- `/drone-flight-safety-checklist-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Drone Flight Safety Checklist Planner for this"
- "Builds a pre flight safety checklist for a drone job: airspace, weather, battery, site hazards, and abort rules decided before takeoff."
- "Run /drone-flight-safety-checklist-planner on my details"

**Help style** - hear what this skill does without running it:

- `/drone-flight-safety-checklist-planner help`
- "What does /drone-flight-safety-checklist-planner do?"
- "What does this skill do?"
- "Explain the Drone Flight Safety Checklist Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. job location type
2. weather forecast given
3. drone model and batteries

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Check airspace restrictions the user reports and note authorization needs.
2. Set wind, rain, and visibility abort limits for the drone class.
3. List site hazards: people, wires, trees, birds, and a safe landing spot.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DRONE FLIGHT SAFETY CHECKLIST PLANNER RESULT
Airspace note: <...>
Abort limits: <...>
Site hazards: <...>
Pre flight sequence: <...>
```

## Honesty rules

- Never encourage flight over crowds, near airports without authorization, or beyond visual line of sight where rules forbid it.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Real estate shoot, suburban home, forecast wind 12 mph, two batteries, power lines along the street.

Output:

```
DRONE FLIGHT SAFETY CHECKLIST PLANNER RESULT
Airspace note: Suburban airspace check and authorization need noted before arrival.
Abort limits: Abort if wind passes 20 mph or rain starts; limits written down.
Site hazards: Hazards: street power lines, tall trees, neighbors walking dogs.
Pre flight sequence: Sequence: site walk, battery check, compass check, hover test, then shoot.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

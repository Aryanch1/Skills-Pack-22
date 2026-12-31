---
name: Delivery Robot Sidewalk Readiness Planner
description: "Assesses whether sidewalk delivery robots fit a neighborhood business: delivery radius, sidewalk conditions, permits, and customer handoff. Trigger with /delivery-robot-sidewalk-readiness-planner, or in plain words such as use Delivery Robot Sidewalk Readiness Planner for this. Help trigger: /delivery-robot-sidewalk-readiness-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Delivery Robot Sidewalk Readiness Planner

Author: Aryanmouli Cherupalli

Theme: Humanoid and Home Robot Readiness 2027

Assesses whether sidewalk delivery robots fit a neighborhood business: delivery radius, sidewalk conditions, permits, and customer handoff.

## How to trigger this skill

**Command style**

- `/delivery-robot-sidewalk-readiness-planner`
- `/delivery-robot-sidewalk-readiness-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Delivery Robot Sidewalk Readiness Planner for this"
- "Assesses whether sidewalk delivery robots fit a neighborhood business: delivery radius, sidewalk conditions, permits, and customer handoff."
- "Run /delivery-robot-sidewalk-readiness-planner on my details"

**Help style** - hear what this skill does without running it:

- `/delivery-robot-sidewalk-readiness-planner help`
- "What does /delivery-robot-sidewalk-readiness-planner do?"
- "What does this skill do?"
- "Explain the Delivery Robot Sidewalk Readiness Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. business type and order volume
2. neighborhood sidewalk notes
3. local permit knowledge

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map realistic delivery radius from robot speed and range notes.
2. Check sidewalk width, crossings, and building access barriers.
3. List permit and insurance questions for the city before signing.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DELIVERY ROBOT SIDEWALK READINESS PLANNER RESULT
Radius map: <...>
Sidewalk barriers: <...>
Permit questions: <...>
Handoff plan: <...>
```

## Honesty rules

- Never assume sidewalk robots are legal in a city without checking local rules first.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Bakery, 60 delivery orders weekly within 1 mile, wide sidewalks, one busy crossing, apartments with locked lobbies.

Output:

```
DELIVERY ROBOT SIDEWALK READINESS PLANNER RESULT
Radius map: Radius 1 mile fits most orders; busy crossing is the choke point.
Sidewalk barriers: Locked lobbies block doorstep handoff for apartment orders.
Permit questions: Ask city about sidewalk robot permits and insurance minimums.
Handoff plan: Handoff: customer meets robot at curb with code entry.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

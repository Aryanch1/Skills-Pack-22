---
name: Aerial Property Photo Shot List Planner
description: "Plans an aerial shot list for a property listing: hero angles, lot boundary views, neighborhood context, and golden hour timing. Trigger with /aerial-property-photo-shot-list-planner, or in plain words such as use Aerial Property Photo Shot List Planner for this. Help trigger: /aerial-property-photo-shot-list-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Aerial Property Photo Shot List Planner

Author: Aryanmouli Cherupalli

Theme: Drone Services Business and Aerial Content 2027

Plans an aerial shot list for a property listing: hero angles, lot boundary views, neighborhood context, and golden hour timing.

## How to trigger this skill

**Command style**

- `/aerial-property-photo-shot-list-planner`
- `/aerial-property-photo-shot-list-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Aerial Property Photo Shot List Planner for this"
- "Plans an aerial shot list for a property listing: hero angles, lot boundary views, neighborhood context, and golden hour timing."
- "Run /aerial-property-photo-shot-list-planner on my details"

**Help style** - hear what this skill does without running it:

- `/aerial-property-photo-shot-list-planner help`
- "What does /aerial-property-photo-shot-list-planner do?"
- "What does this skill do?"
- "Explain the Aerial Property Photo Shot List Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. property type and lot size
2. listing selling points
3. sun direction and shoot time

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Order shots from hero front angle to lot and neighborhood context.
2. Match each shot to a selling point the agent named.
3. Set shoot window from sun direction so the front facade is lit.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AERIAL PROPERTY PHOTO SHOT LIST PLANNER RESULT
Shot list in order: <...>
Selling point match: <...>
Shoot window: <...>
Backup plan: <...>
```

## Honesty rules

- Never promise a view or angle the site, trees, or airspace rules will not allow.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Two story home, large backyard with pool, near a lake, front faces west, shoot planned Saturday.

Output:

```
AERIAL PROPERTY PHOTO SHOT LIST PLANNER RESULT
Shot list in order: Shots: front hero, backyard pool reveal, lot top down, lake context, street approach.
Selling point match: Pool and lake shots matched to the two named selling points.
Shoot window: Shoot late afternoon so west facing front is lit.
Backup plan: Backup: overcast morning slot if wind cancels Saturday.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

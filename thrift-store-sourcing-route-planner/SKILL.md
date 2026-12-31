---
name: Thrift Store Sourcing Route Planner
description: "Plans a thrift sourcing route: store order by restock patterns, category focus per store, and a time budget that keeps hourly return honest. Trigger with /thrift-store-sourcing-route-planner, or in plain words such as use Thrift Store Sourcing Route Planner for this. Help trigger: /thrift-store-sourcing-route-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Thrift Store Sourcing Route Planner

Author: Aryanmouli Cherupalli

Theme: Resale Thrift and Sneaker Flipping Systems 2027

Plans a thrift sourcing route: store order by restock patterns, category focus per store, and a time budget that keeps hourly return honest.

## How to trigger this skill

**Command style**

- `/thrift-store-sourcing-route-planner`
- `/thrift-store-sourcing-route-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Thrift Store Sourcing Route Planner for this"
- "Plans a thrift sourcing route: store order by restock patterns, category focus per store, and a time budget that keeps hourly return honest."
- "Run /thrift-store-sourcing-route-planner on my details"

**Help style** - hear what this skill does without running it:

- `/thrift-store-sourcing-route-planner help`
- "What does /thrift-store-sourcing-route-planner do?"
- "What does this skill do?"
- "Explain the Thrift Store Sourcing Route Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. stores within reach
2. categories you know well
3. hours available weekly

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rank stores by restock timing and category strength from user notes.
2. Assign one category focus per store to avoid wandering.
3. Set a per store time cap and walk away rule.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
THRIFT STORE SOURCING ROUTE PLANNER RESULT
Route order: <...>
Category focus: <...>
Time caps: <...>
Walk away rule: <...>
```

## Honesty rules

- Never buy outside your knowledge categories hoping for luck; unknown items stay on the rack.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Four thrift stores within 20 minutes, knows denim and sneakers, 6 hours weekly, restocks noted Monday and Thursday mornings.

Output:

```
THRIFT STORE SOURCING ROUTE PLANNER RESULT
Route order: Route starts at the two Monday restock stores, then Thursday pair.
Category focus: Denim at store one, sneakers at store two, both checked at others.
Time caps: 45 minutes per store maximum, timer on entry.
Walk away rule: Walk away when the focus racks are picked over; no filler buys.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

---
name: Resale Inventory Aging Clearance Planner
description: "Finds aging resale inventory and plans clearance: days listed, price drops, bundle offers, and a donate or liquidate cutoff. Trigger with /resale-inventory-aging-clearance-planner, or in plain words such as use Resale Inventory Aging Clearance Planner for this. Help trigger: /resale-inventory-aging-clearance-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Resale Inventory Aging Clearance Planner

Author: Aryanmouli Cherupalli

Theme: Resale Thrift and Sneaker Flipping Systems 2027

Finds aging resale inventory and plans clearance: days listed, price drops, bundle offers, and a donate or liquidate cutoff.

## How to trigger this skill

**Command style**

- `/resale-inventory-aging-clearance-planner`
- `/resale-inventory-aging-clearance-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Resale Inventory Aging Clearance Planner for this"
- "Finds aging resale inventory and plans clearance: days listed, price drops, bundle offers, and a donate or liquidate cutoff."
- "Run /resale-inventory-aging-clearance-planner on my details"

**Help style** - hear what this skill does without running it:

- `/resale-inventory-aging-clearance-planner help`
- "What does /resale-inventory-aging-clearance-planner do?"
- "What does this skill do?"
- "Explain the Resale Inventory Aging Clearance Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. inventory list with list dates
2. cost per item
3. storage space pressure

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort inventory by days listed and capital tied up.
2. Set price drop steps at 30, 60, and 90 days.
3. Decide bundle, donate, or liquidate for the oldest items.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RESALE INVENTORY AGING CLEARANCE PLANNER RESULT
Aging report: <...>
Price drop steps: <...>
Bundle candidates: <...>
Cutoff rule: <...>
```

## Honesty rules

- Never keep raising storage cost to protect sunk cost; old inventory must move.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 80 items listed, 25 older than 90 days tying up 900 in cost, storage shelf full.

Output:

```
RESALE INVENTORY AGING CLEARANCE PLANNER RESULT
Aging report: 25 items over 90 days hold 900 of cost; listed oldest first.
Price drop steps: Drops: 15 percent at 30 days, 30 at 60, 50 at 90.
Bundle candidates: Slow small items bundled into lots of three.
Cutoff rule: Anything unsold at 120 days donated or liquidated.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

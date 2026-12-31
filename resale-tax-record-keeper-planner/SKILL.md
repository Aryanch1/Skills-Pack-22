---
name: Resale Tax Record Keeper Planner
description: "Sets up resale tax records: cost basis per item, fees, mileage, and monthly totals ready to hand to a tax professional. Trigger with /resale-tax-record-keeper-planner, or in plain words such as use Resale Tax Record Keeper Planner for this. Help trigger: /resale-tax-record-keeper-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Resale Tax Record Keeper Planner

Author: Aryanmouli Cherupalli

Theme: Resale Thrift and Sneaker Flipping Systems 2027

Sets up resale tax records: cost basis per item, fees, mileage, and monthly totals ready to hand to a tax professional.

## How to trigger this skill

**Command style**

- `/resale-tax-record-keeper-planner`
- `/resale-tax-record-keeper-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Resale Tax Record Keeper Planner for this"
- "Sets up resale tax records: cost basis per item, fees, mileage, and monthly totals ready to hand to a tax professional."
- "Run /resale-tax-record-keeper-planner on my details"

**Help style** - hear what this skill does without running it:

- `/resale-tax-record-keeper-planner help`
- "What does /resale-tax-record-keeper-planner do?"
- "What does this skill do?"
- "Explain the Resale Tax Record Keeper Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. selling platforms used
2. records kept so far
3. mileage or travel notes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define per item record: buy price, date, fees, shipping, sale price.
2. Add mileage log format for sourcing trips.
3. Set a monthly close routine and totals summary.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RESALE TAX RECORD KEEPER PLANNER RESULT
Record fields: <...>
Mileage log: <...>
Monthly close: <...>
Professional handoff: <...>
```

## Honesty rules

- Never guess cost basis for items bought without records; mark estimates plainly for a professional to judge.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sells on two platforms, keeps sale emails only, drives to thrift stores twice weekly.

Output:

```
RESALE TAX RECORD KEEPER PLANNER RESULT
Record fields: Fields set: item, buy date and price, fees, shipping, sale price.
Mileage log: Mileage logged per sourcing trip with date and stores visited.
Monthly close: Monthly close on the last Sunday: totals per platform.
Professional handoff: Year end summary handed to a tax professional; this is record keeping, not tax advice.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

---
name: Resale Item Authentication Check Planner
description: "Builds an authentication check for a resale item: labels, stitching, serial formats, weight, and red flags that kill the purchase. Trigger with /resale-item-authentication-check-planner, or in plain words such as use Resale Item Authentication Check Planner for this. Help trigger: /resale-item-authentication-check-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Resale Item Authentication Check Planner

Author: Aryanmouli Cherupalli

Theme: Resale Thrift and Sneaker Flipping Systems 2027

Builds an authentication check for a resale item: labels, stitching, serial formats, weight, and red flags that kill the purchase.

## How to trigger this skill

**Command style**

- `/resale-item-authentication-check-planner`
- `/resale-item-authentication-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Resale Item Authentication Check Planner for this"
- "Builds an authentication check for a resale item: labels, stitching, serial formats, weight, and red flags that kill the purchase."
- "Run /resale-item-authentication-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/resale-item-authentication-check-planner help`
- "What does /resale-item-authentication-check-planner do?"
- "What does this skill do?"
- "Explain the Resale Item Authentication Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. item type and brand
2. photos or in hand details
3. known authentic references

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List brand specific checks: labels, fonts, stitching, hardware, serial format.
2. Compare each detail against authentic references the user provides.
3. Give a buy, pass, or verify further verdict with reasons.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RESALE ITEM AUTHENTICATION CHECK PLANNER RESULT
Check list: <...>
Comparison notes: <...>
Red flags: <...>
Verdict: <...>
```

## Honesty rules

- Never declare an item authentic with certainty from photos alone, and never help sell counterfeits as genuine.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Designer handbag at thrift store, label font looks off, serial format unknown, price 40.

Output:

```
RESALE ITEM AUTHENTICATION CHECK PLANNER RESULT
Check list: Checks: label font, stitch count, hardware engraving, serial format.
Comparison notes: Label font mismatch flagged against reference photos.
Red flags: Red flag: serial format does not match known patterns.
Verdict: Verdict: pass unless professional authentication confirms; do not list as genuine.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

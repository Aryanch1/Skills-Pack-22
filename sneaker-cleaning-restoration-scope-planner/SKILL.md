---
name: Sneaker Cleaning Restoration Scope Planner
description: "Scopes sneaker cleaning and restoration before resale: what cleaning fixes, what needs repair, and when restoration cost kills the flip. Trigger with /sneaker-cleaning-restoration-scope-planner, or in plain words such as use Sneaker Cleaning Restoration Scope Planner for this. Help trigger: /sneaker-cleaning-restoration-scope-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Sneaker Cleaning Restoration Scope Planner

Author: Aryanmouli Cherupalli

Theme: Resale Thrift and Sneaker Flipping Systems 2027

Scopes sneaker cleaning and restoration before resale: what cleaning fixes, what needs repair, and when restoration cost kills the flip.

## How to trigger this skill

**Command style**

- `/sneaker-cleaning-restoration-scope-planner`
- `/sneaker-cleaning-restoration-scope-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Sneaker Cleaning Restoration Scope Planner for this"
- "Scopes sneaker cleaning and restoration before resale: what cleaning fixes, what needs repair, and when restoration cost kills the flip."
- "Run /sneaker-cleaning-restoration-scope-planner on my details"

**Help style** - hear what this skill does without running it:

- `/sneaker-cleaning-restoration-scope-planner help`
- "What does /sneaker-cleaning-restoration-scope-planner do?"
- "What does this skill do?"
- "Explain the Sneaker Cleaning Restoration Scope Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. sneaker condition notes
2. expected sale price cleaned
3. supplies and time available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Separate dirt that cleaning removes from damage it cannot.
2. Estimate restoration time and supply cost per pair.
3. Decide clean, repair, sell as is, or pass.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SNEAKER CLEANING RESTORATION SCOPE PLANNER RESULT
Cleanable issues: <...>
Damage list: <...>
Time and cost estimate: <...>
Decision: <...>
```

## Honesty rules

- Never use harsh chemicals or paint to hide damage that buyers will discover; disclose restoration in listings.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: White leather sneakers, scuffed toes, yellowed soles, one loose stitch, cleaned pairs sell about 110.

Output:

```
SNEAKER CLEANING RESTORATION SCOPE PLANNER RESULT
Cleanable issues: Surface dirt and scuffs cleanable; sole yellowing partly reversible.
Damage list: Loose stitch needs repair or disclosure.
Time and cost estimate: About 45 minutes and 4 in supplies estimated.
Decision: Clean and disclose stitch; expected margin still positive.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

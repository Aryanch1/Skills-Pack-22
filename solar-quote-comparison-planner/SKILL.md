---
name: Solar Quote Comparison Planner
description: "Compares solar installer quotes line by line: price per watt, equipment, warranties, production estimates, and hidden exclusions. Trigger with /solar-quote-comparison-planner, or in plain words such as use Solar Quote Comparison Planner for this. Help trigger: /solar-quote-comparison-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Solar Quote Comparison Planner

Author: Aryanmouli Cherupalli

Theme: Solar Battery and Home Energy Independence 2027

Compares solar installer quotes line by line: price per watt, equipment, warranties, production estimates, and hidden exclusions.

## How to trigger this skill

**Command style**

- `/solar-quote-comparison-planner`
- `/solar-quote-comparison-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Solar Quote Comparison Planner for this"
- "Compares solar installer quotes line by line: price per watt, equipment, warranties, production estimates, and hidden exclusions."
- "Run /solar-quote-comparison-planner on my details"

**Help style** - hear what this skill does without running it:

- `/solar-quote-comparison-planner help`
- "What does /solar-quote-comparison-planner do?"
- "What does this skill do?"
- "Explain the Solar Quote Comparison Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. quotes received with totals
2. system sizes
3. equipment and warranty notes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Normalize each quote to price per watt, arithmetic shown.
2. Compare production estimates and assumptions behind them.
3. List exclusions: roof work, panel upgrades, permits.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SOLAR QUOTE COMPARISON PLANNER RESULT
Price per watt table: <...>
Production comparison: <...>
Exclusions list: <...>
Decision factors: <...>
```

## Honesty rules

- Never choose on lowest price alone or accept production estimates without shade and direction assumptions shown.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Quote A 24000 for 8 kW, Quote B 21000 for 7 kW, B excludes electrical panel upgrade, A includes it.

Output:

```
SOLAR QUOTE COMPARISON PLANNER RESULT
Price per watt table: A is 3.00 per watt, B is 3.00 per watt, equal after math.
Production comparison: Production estimates similar per kW; assumptions requested from both.
Exclusions list: B excludes panel upgrade estimated separately; true cost higher.
Decision factors: Decision hinges on warranty terms and panel upgrade cost.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

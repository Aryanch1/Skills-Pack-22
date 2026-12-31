---
name: Rooftop Solar Fit Assessment Planner
description: "Assesses rooftop solar fit from roof direction, shade, age, and electricity usage before any installer quote, so quotes can be judged. Trigger with /rooftop-solar-fit-assessment-planner, or in plain words such as use Rooftop Solar Fit Assessment Planner for this. Help trigger: /rooftop-solar-fit-assessment-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Rooftop Solar Fit Assessment Planner

Author: Aryanmouli Cherupalli

Theme: Solar Battery and Home Energy Independence 2027

Assesses rooftop solar fit from roof direction, shade, age, and electricity usage before any installer quote, so quotes can be judged.

## How to trigger this skill

**Command style**

- `/rooftop-solar-fit-assessment-planner`
- `/rooftop-solar-fit-assessment-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Rooftop Solar Fit Assessment Planner for this"
- "Assesses rooftop solar fit from roof direction, shade, age, and electricity usage before any installer quote, so quotes can be judged."
- "Run /rooftop-solar-fit-assessment-planner on my details"

**Help style** - hear what this skill does without running it:

- `/rooftop-solar-fit-assessment-planner help`
- "What does /rooftop-solar-fit-assessment-planner do?"
- "What does this skill do?"
- "Explain the Rooftop Solar Fit Assessment Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. roof direction and size
2. shade sources
3. monthly electricity usage
4. roof age

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score sun exposure from direction and shade notes.
2. Estimate system size range from usage the user gives.
3. Flag roof age or repair needs that should come before panels.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ROOFTOP SOLAR FIT ASSESSMENT PLANNER RESULT
Sun score: <...>
Size range: <...>
Roof readiness: <...>
Quote questions: <...>
```

## Honesty rules

- Never promise savings or payback without installer engineering and local rate data; this is a fit check only.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: South facing roof, partial tree shade mornings, usage 900 kWh monthly, roof 12 years old.

Output:

```
ROOFTOP SOLAR FIT ASSESSMENT PLANNER RESULT
Sun score: Sun score good: south facing, morning shade only.
Size range: Size range roughly 7 to 9 kW for 900 kWh monthly usage, estimate labeled.
Roof readiness: Roof at 12 years: ask about remaining life before panels.
Quote questions: Questions: shade analysis, panel warranty, roof warranty impact.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

---
name: Drone Roof Inspection Report Planner
description: "Turns drone roof photos into a clear inspection report: sections photographed, visible damage notes, and what needs a human on the roof to confirm. Trigger with /drone-roof-inspection-report-planner, or in plain words such as use Drone Roof Inspection Report Planner for this. Help trigger: /drone-roof-inspection-report-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Drone Roof Inspection Report Planner

Author: Aryanmouli Cherupalli

Theme: Drone Services Business and Aerial Content 2027

Turns drone roof photos into a clear inspection report: sections photographed, visible damage notes, and what needs a human on the roof to confirm.

## How to trigger this skill

**Command style**

- `/drone-roof-inspection-report-planner`
- `/drone-roof-inspection-report-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Drone Roof Inspection Report Planner for this"
- "Turns drone roof photos into a clear inspection report: sections photographed, visible damage notes, and what needs a human on the roof to confirm."
- "Run /drone-roof-inspection-report-planner on my details"

**Help style** - hear what this skill does without running it:

- `/drone-roof-inspection-report-planner help`
- "What does /drone-roof-inspection-report-planner do?"
- "What does this skill do?"
- "Explain the Drone Roof Inspection Report Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. roof sections photographed
2. visible damage notes
3. roof age and material if known

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Organize findings by roof section with photo references.
2. Separate visible damage from suspected issues needing closer inspection.
3. Write next step recommendations without diagnosing structural condition.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DRONE ROOF INSPECTION REPORT PLANNER RESULT
Section findings: <...>
Visible damage: <...>
Needs closer look: <...>
Next steps: <...>
```

## Honesty rules

- Never certify a roof as sound or leak free from photos alone; report only what is visible.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Asphalt shingle roof, photos of four sections, missing shingles on south slope, moss on north, age unknown.

Output:

```
DRONE ROOF INSPECTION REPORT PLANNER RESULT
Section findings: Findings organized south, north, east, west with photo numbers.
Visible damage: Visible: missing shingles south slope, moss growth north slope.
Needs closer look: Flashing condition needs closer human inspection.
Next steps: Next: roofer quote for south slope repair and moss treatment.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

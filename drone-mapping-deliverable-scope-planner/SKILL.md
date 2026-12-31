---
name: Drone Mapping Deliverable Scope Planner
description: "Scopes a drone mapping job: area size, ground control needs, deliverable formats, accuracy expectations, and flight time estimate. Trigger with /drone-mapping-deliverable-scope-planner, or in plain words such as use Drone Mapping Deliverable Scope Planner for this. Help trigger: /drone-mapping-deliverable-scope-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Drone Mapping Deliverable Scope Planner

Author: Aryanmouli Cherupalli

Theme: Drone Services Business and Aerial Content 2027

Scopes a drone mapping job: area size, ground control needs, deliverable formats, accuracy expectations, and flight time estimate.

## How to trigger this skill

**Command style**

- `/drone-mapping-deliverable-scope-planner`
- `/drone-mapping-deliverable-scope-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Drone Mapping Deliverable Scope Planner for this"
- "Scopes a drone mapping job: area size, ground control needs, deliverable formats, accuracy expectations, and flight time estimate."
- "Run /drone-mapping-deliverable-scope-planner on my details"

**Help style** - hear what this skill does without running it:

- `/drone-mapping-deliverable-scope-planner help`
- "What does /drone-mapping-deliverable-scope-planner do?"
- "What does this skill do?"
- "Explain the Drone Mapping Deliverable Scope Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. site area and terrain
2. deliverables wanted
3. accuracy needed

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Estimate flight lines and battery swaps from area and overlap.
2. Decide ground control points needed for the accuracy requested.
3. List deliverable formats and what each is used for.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DRONE MAPPING DELIVERABLE SCOPE PLANNER RESULT
Flight estimate: <...>
Ground control plan: <...>
Deliverables: <...>
Accuracy expectation: <...>
```

## Honesty rules

- Never promise survey grade accuracy without ground control and licensed surveyor involvement where required.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Construction site 20 acres flat, wants orthomosaic and volume estimate, accuracy within a few inches.

Output:

```
DRONE MAPPING DELIVERABLE SCOPE PLANNER RESULT
Flight estimate: About 2 flights with battery swap at standard overlap.
Ground control plan: Five ground control points recommended for inch level work.
Deliverables: Deliverables: orthomosaic map, elevation model, stockpile volumes.
Accuracy expectation: Accuracy expectation stated as estimate, not survey certification.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

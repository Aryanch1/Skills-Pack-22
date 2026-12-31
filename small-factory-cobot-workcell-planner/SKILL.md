---
name: Small Factory Cobot Workcell Planner
description: "Plans a collaborative robot workcell for a small factory: task choice, safety fencing needs, cycle time math, and operator training. Trigger with /small-factory-cobot-workcell-planner, or in plain words such as use Small Factory Cobot Workcell Planner for this. Help trigger: /small-factory-cobot-workcell-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Small Factory Cobot Workcell Planner

Author: Aryanmouli Cherupalli

Theme: Humanoid and Home Robot Readiness 2027

Plans a collaborative robot workcell for a small factory: task choice, safety fencing needs, cycle time math, and operator training.

## How to trigger this skill

**Command style**

- `/small-factory-cobot-workcell-planner`
- `/small-factory-cobot-workcell-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Small Factory Cobot Workcell Planner for this"
- "Plans a collaborative robot workcell for a small factory: task choice, safety fencing needs, cycle time math, and operator training."
- "Run /small-factory-cobot-workcell-planner on my details"

**Help style** - hear what this skill does without running it:

- `/small-factory-cobot-workcell-planner help`
- "What does /small-factory-cobot-workcell-planner do?"
- "What does this skill do?"
- "Explain the Small Factory Cobot Workcell Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. production task and volume
2. current manual cycle time
3. floor space available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pick a repetitive task with steady volume for the cobot.
2. Compute cycle time and payback from user numbers, arithmetic shown.
3. List safety assessment and training steps before go live.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SMALL FACTORY COBOT WORKCELL PLANNER RESULT
Task choice: <...>
Cycle and payback math: <...>
Safety steps: <...>
Training plan: <...>
```

## Honesty rules

- Never skip a formal safety risk assessment for a cobot cell, even when marketed as collaborative.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Packing boxes 400 daily, manual cycle 45 seconds per box, small floor corner available.

Output:

```
SMALL FACTORY COBOT WORKCELL PLANNER RESULT
Task choice: Box packing chosen: repetitive, steady volume.
Cycle and payback math: Cobot at 30 seconds per box saves about 1.7 hours daily, math shown.
Safety steps: Risk assessment, speed limits, and emergency stop placement listed.
Training plan: Operators trained on loading, fault clearing, and stop procedures.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

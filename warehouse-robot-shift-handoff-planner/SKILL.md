---
name: Warehouse Robot Shift Handoff Planner
description: "Designs shift handoffs between warehouse robots and human pickers: task queues, exception handling, and who owns stuck items. Trigger with /warehouse-robot-shift-handoff-planner, or in plain words such as use Warehouse Robot Shift Handoff Planner for this. Help trigger: /warehouse-robot-shift-handoff-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Warehouse Robot Shift Handoff Planner

Author: Aryanmouli Cherupalli

Theme: Humanoid and Home Robot Readiness 2027

Designs shift handoffs between warehouse robots and human pickers: task queues, exception handling, and who owns stuck items.

## How to trigger this skill

**Command style**

- `/warehouse-robot-shift-handoff-planner`
- `/warehouse-robot-shift-handoff-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Warehouse Robot Shift Handoff Planner for this"
- "Designs shift handoffs between warehouse robots and human pickers: task queues, exception handling, and who owns stuck items."
- "Run /warehouse-robot-shift-handoff-planner on my details"

**Help style** - hear what this skill does without running it:

- `/warehouse-robot-shift-handoff-planner help`
- "What does /warehouse-robot-shift-handoff-planner do?"
- "What does this skill do?"
- "Explain the Warehouse Robot Shift Handoff Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. robot types in use
2. picker team size
3. common exceptions

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split tasks between robots and humans by weight, fragility, and speed.
2. Define exception queue for damaged, misplaced, or unreadable items.
3. Write the shift handoff log both sides update.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WAREHOUSE ROBOT SHIFT HANDOFF PLANNER RESULT
Task split: <...>
Exception queue: <...>
Handoff log: <...>
Escalation rule: <...>
```

## Honesty rules

- Never let exception items sit unowned between shifts; every stuck item gets a named owner.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Goods to person robots bring shelves, 6 human pickers, exceptions: damaged boxes, wrong items, empty locations.

Output:

```
WAREHOUSE ROBOT SHIFT HANDOFF PLANNER RESULT
Task split: Robots move shelves; humans pick fragile and heavy items.
Exception queue: Exceptions go to a marked station with photo and reason.
Handoff log: Log: shift, exceptions count, robot faults, items pending.
Escalation rule: Unresolved exceptions escalate to shift lead before handoff ends.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

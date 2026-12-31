---
name: FPV Cinematic Shot Sequence Planner
description: "Sequences an FPV cinematic drone shot: entry line, reveal moment, speed changes, and a safe exit, rehearsed in passes before the take. Trigger with /fpv-cinematic-shot-sequence-planner, or in plain words such as use FPV Cinematic Shot Sequence Planner for this. Help trigger: /fpv-cinematic-shot-sequence-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# FPV Cinematic Shot Sequence Planner

Author: Aryanmouli Cherupalli

Theme: Drone Services Business and Aerial Content 2027

Sequences an FPV cinematic drone shot: entry line, reveal moment, speed changes, and a safe exit, rehearsed in passes before the take.

## How to trigger this skill

**Command style**

- `/fpv-cinematic-shot-sequence-planner`
- `/fpv-cinematic-shot-sequence-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use FPV Cinematic Shot Sequence Planner for this"
- "Sequences an FPV cinematic drone shot: entry line, reveal moment, speed changes, and a safe exit, rehearsed in passes before the take."
- "Run /fpv-cinematic-shot-sequence-planner on my details"

**Help style** - hear what this skill does without running it:

- `/fpv-cinematic-shot-sequence-planner help`
- "What does /fpv-cinematic-shot-sequence-planner do?"
- "What does this skill do?"
- "Explain the FPV Cinematic Shot Sequence Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. location and subject
2. desired reveal
3. pilot skill level

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Design the flight line from entry to reveal to exit.
2. Mark speed and altitude changes per segment.
3. Plan rehearsal passes at low speed before the full take.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FPV CINEMATIC SHOT SEQUENCE PLANNER RESULT
Flight line: <...>
Segment notes: <...>
Rehearsal passes: <...>
Safety exit: <...>
```

## Honesty rules

- Never plan a line over people or through tight gaps beyond the pilot proven skill.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Beach house FPV tour, reveal from dunes to ocean view, intermediate pilot, no people on site.

Output:

```
FPV CINEMATIC SHOT SEQUENCE PLANNER RESULT
Flight line: Line: dune approach, rise over roofline, ocean reveal, beach exit.
Segment notes: Slow entry, faster reveal climb, gentle exit turn.
Rehearsal passes: Two slow rehearsal passes before the recorded take.
Safety exit: Exit always toward open beach, never over the house crowd side.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

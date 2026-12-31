---
name: Robot Pet Interaction Safety Planner
description: "Plans safe introduction of a home robot to pets: gradual exposure, escape routes, feeding area rules, and stress signs to stop. Trigger with /robot-pet-interaction-safety-planner, or in plain words such as use Robot Pet Interaction Safety Planner for this. Help trigger: /robot-pet-interaction-safety-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Robot Pet Interaction Safety Planner

Author: Aryanmouli Cherupalli

Theme: Humanoid and Home Robot Readiness 2027

Plans safe introduction of a home robot to pets: gradual exposure, escape routes, feeding area rules, and stress signs to stop.

## How to trigger this skill

**Command style**

- `/robot-pet-interaction-safety-planner`
- `/robot-pet-interaction-safety-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Robot Pet Interaction Safety Planner for this"
- "Plans safe introduction of a home robot to pets: gradual exposure, escape routes, feeding area rules, and stress signs to stop."
- "Run /robot-pet-interaction-safety-planner on my details"

**Help style** - hear what this skill does without running it:

- `/robot-pet-interaction-safety-planner help`
- "What does /robot-pet-interaction-safety-planner do?"
- "What does this skill do?"
- "Explain the Robot Pet Interaction Safety Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. pet type and temperament
2. robot type and sounds
3. home layout

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Stage introduction from powered off to moving at distance.
2. Protect feeding, litter, and sleeping zones as robot free.
3. List pet stress signs that pause the introduction.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ROBOT PET INTERACTION SAFETY PLANNER RESULT
Introduction stages: <...>
Protected zones: <...>
Stress signs: <...>
Stop rule: <...>
```

## Honesty rules

- Never force a pet to interact with a robot or block its escape route.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Nervous rescue dog, mobile tidying robot with soft chime, open plan living room.

Output:

```
ROBOT PET INTERACTION SAFETY PLANNER RESULT
Introduction stages: Stage 1 robot off in corner; stage 2 moving in another room; stage 3 same room with dog free to leave.
Protected zones: Dog bed and food bowls stay robot free zones.
Stress signs: Stress signs: tucked tail, pacing, refusing treats.
Stop rule: Stop and return a stage if stress signs appear twice.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

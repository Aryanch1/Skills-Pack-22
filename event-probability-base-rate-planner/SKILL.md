---
name: Event Probability Base Rate Planner
description: "Estimates an event probability from base rates first: how often similar events happened, then adjustments for current evidence. Trigger with /event-probability-base-rate-planner, or in plain words such as use Event Probability Base Rate Planner for this. Help trigger: /event-probability-base-rate-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Event Probability Base Rate Planner

Author: Aryanmouli Cherupalli

Theme: Prediction Markets and Event Contract Literacy 2027

Estimates an event probability from base rates first: how often similar events happened, then adjustments for current evidence.

## How to trigger this skill

**Command style**

- `/event-probability-base-rate-planner`
- `/event-probability-base-rate-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Event Probability Base Rate Planner for this"
- "Estimates an event probability from base rates first: how often similar events happened, then adjustments for current evidence."
- "Run /event-probability-base-rate-planner on my details"

**Help style** - hear what this skill does without running it:

- `/event-probability-base-rate-planner help`
- "What does /event-probability-base-rate-planner do?"
- "What does this skill do?"
- "Explain the Event Probability Base Rate Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. event being estimated
2. historical similar events
3. current evidence notes

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Find the base rate from similar past events the user provides.
2. Adjust up or down for specific current evidence, each adjustment named.
3. State a probability range, not false precision.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
EVENT PROBABILITY BASE RATE PLANNER RESULT
Base rate: <...>
Adjustments: <...>
Probability range: <...>
What would change it: <...>
```

## Honesty rules

- Never present a probability as certainty, and never skip the base rate for a vivid story.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Estimating a product launch delay. Past 10 launches from this company: 6 delayed. Current: beta testing started early.

Output:

```
EVENT PROBABILITY BASE RATE PLANNER RESULT
Base rate: Base rate 60 percent delayed from 6 of 10 past launches.
Adjustments: Early beta adjusts down modestly; no other evidence given.
Probability range: Range 45 to 55 percent delay, not a single exact number.
What would change it: A missed beta milestone would push the range back up.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

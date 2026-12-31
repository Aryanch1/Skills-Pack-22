---
name: Sports Event Probability Sanity Planner
description: "Sanity checks a sports event probability against team records, injuries, and home advantage before believing a market or model number. Trigger with /sports-event-probability-sanity-planner, or in plain words such as use Sports Event Probability Sanity Planner for this. Help trigger: /sports-event-probability-sanity-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Sports Event Probability Sanity Planner

Author: Aryanmouli Cherupalli

Theme: Prediction Markets and Event Contract Literacy 2027

Sanity checks a sports event probability against team records, injuries, and home advantage before believing a market or model number.

## How to trigger this skill

**Command style**

- `/sports-event-probability-sanity-planner`
- `/sports-event-probability-sanity-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Sports Event Probability Sanity Planner for this"
- "Sanity checks a sports event probability against team records, injuries, and home advantage before believing a market or model number."
- "Run /sports-event-probability-sanity-planner on my details"

**Help style** - hear what this skill does without running it:

- `/sports-event-probability-sanity-planner help`
- "What does /sports-event-probability-sanity-planner do?"
- "What does this skill do?"
- "Explain the Sports Event Probability Sanity Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. teams and records
2. injury or lineup news
3. market or model probability

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Build a rough probability from records and home advantage.
2. Adjust for confirmed injuries only, not rumors.
3. Compare your range to the market number and explain gaps.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SPORTS EVENT PROBABILITY SANITY PLANNER RESULT
Record based range: <...>
Injury adjustments: <...>
Market comparison: <...>
Gap explanation: <...>
```

## Honesty rules

- Never encourage betting as a money strategy; this is probability literacy, and losses are the common outcome.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Home team 8 and 2, visitors 5 and 5, home star player confirmed out, market shows home 65 percent.

Output:

```
SPORTS EVENT PROBABILITY SANITY PLANNER RESULT
Record based range: Records plus home edge suggest about 70 percent before injuries.
Injury adjustments: Star player out adjusts down to roughly 55 to 60 percent.
Market comparison: Market at 65 looks high against the adjusted range.
Gap explanation: Gap may reflect replacement quality; verify lineup before trusting either number.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

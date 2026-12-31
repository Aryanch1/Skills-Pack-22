---
name: Election Forecast Model Literacy Planner
description: "Explains how to read an election forecast model: win probability versus vote share, uncertainty bands, and why models disagree. Trigger with /election-forecast-model-literacy-planner, or in plain words such as use Election Forecast Model Literacy Planner for this. Help trigger: /election-forecast-model-literacy-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Election Forecast Model Literacy Planner

Author: Aryanmouli Cherupalli

Theme: Prediction Markets and Event Contract Literacy 2027

Explains how to read an election forecast model: win probability versus vote share, uncertainty bands, and why models disagree.

## How to trigger this skill

**Command style**

- `/election-forecast-model-literacy-planner`
- `/election-forecast-model-literacy-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Election Forecast Model Literacy Planner for this"
- "Explains how to read an election forecast model: win probability versus vote share, uncertainty bands, and why models disagree."
- "Run /election-forecast-model-literacy-planner on my details"

**Help style** - hear what this skill does without running it:

- `/election-forecast-model-literacy-planner help`
- "What does /election-forecast-model-literacy-planner do?"
- "What does this skill do?"
- "Explain the Election Forecast Model Literacy Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. forecast numbers seen
2. polling averages given
3. model differences noted

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Separate win probability from expected vote share in plain words.
2. Read the uncertainty band, not just the headline number.
3. List why two models differ: turnout, weighting, fundamentals.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ELECTION FORECAST MODEL LITERACY PLANNER RESULT
Probability explained: <...>
Uncertainty band: <...>
Model differences: <...>
Reading rule: <...>
```

## Honesty rules

- Never report a forecast probability as a predicted winner with certainty; 70 percent loses three times in ten.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Forecast shows Candidate A 68 percent win probability, polling average A plus 3, second model shows 55 percent.

Output:

```
ELECTION FORECAST MODEL LITERACY PLANNER RESULT
Probability explained: 68 percent means A wins about two times in three, not a guarantee.
Uncertainty band: Vote share band overlaps; race is competitive, not decided.
Model differences: Models differ on turnout assumptions, named plainly.
Reading rule: Rule: quote probability with its band and model name.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

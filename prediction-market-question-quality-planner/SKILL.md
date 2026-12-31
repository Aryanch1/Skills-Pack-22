---
name: Prediction Market Question Quality Planner
description: "Judges whether a prediction market question is well formed: clear resolution source, deadline, and wording that cannot be argued either way. Trigger with /prediction-market-question-quality-planner, or in plain words such as use Prediction Market Question Quality Planner for this. Help trigger: /prediction-market-question-quality-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Prediction Market Question Quality Planner

Author: Aryanmouli Cherupalli

Theme: Prediction Markets and Event Contract Literacy 2027

Judges whether a prediction market question is well formed: clear resolution source, deadline, and wording that cannot be argued either way.

## How to trigger this skill

**Command style**

- `/prediction-market-question-quality-planner`
- `/prediction-market-question-quality-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Prediction Market Question Quality Planner for this"
- "Judges whether a prediction market question is well formed: clear resolution source, deadline, and wording that cannot be argued either way."
- "Run /prediction-market-question-quality-planner on my details"

**Help style** - hear what this skill does without running it:

- `/prediction-market-question-quality-planner help`
- "What does /prediction-market-question-quality-planner do?"
- "What does this skill do?"
- "Explain the Prediction Market Question Quality Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. market question text
2. resolution rules given
3. deadline

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Check the question names an exact outcome, source, and deadline.
2. Flag ambiguous words like soon, major, or likely in resolution text.
3. Rate question quality and list what to verify before trusting the price.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PREDICTION MARKET QUESTION QUALITY PLANNER RESULT
Clarity checks: <...>
Ambiguity flags: <...>
Resolution source: <...>
Quality rating: <...>
```

## Honesty rules

- Never treat a market price as truth when resolution wording is ambiguous; flag it and move on.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Question: Will the team win the championship this year? Resolution: official league result, deadline season end.

Output:

```
PREDICTION MARKET QUESTION QUALITY PLANNER RESULT
Clarity checks: Outcome, source, and deadline all named clearly.
Ambiguity flags: No ambiguous words in resolution text.
Resolution source: Official league result is the resolution source.
Quality rating: Quality rating high; price can be read as crowd estimate.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

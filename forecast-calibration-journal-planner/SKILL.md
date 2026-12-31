---
name: Forecast Calibration Journal Planner
description: "Keeps a forecast calibration journal: predictions with probabilities, outcomes, and scoring that shows whether your 70 percent means 70 percent. Trigger with /forecast-calibration-journal-planner, or in plain words such as use Forecast Calibration Journal Planner for this. Help trigger: /forecast-calibration-journal-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Forecast Calibration Journal Planner

Author: Aryanmouli Cherupalli

Theme: Prediction Markets and Event Contract Literacy 2027

Keeps a forecast calibration journal: predictions with probabilities, outcomes, and scoring that shows whether your 70 percent means 70 percent.

## How to trigger this skill

**Command style**

- `/forecast-calibration-journal-planner`
- `/forecast-calibration-journal-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Forecast Calibration Journal Planner for this"
- "Keeps a forecast calibration journal: predictions with probabilities, outcomes, and scoring that shows whether your 70 percent means 70 percent."
- "Run /forecast-calibration-journal-planner on my details"

**Help style** - hear what this skill does without running it:

- `/forecast-calibration-journal-planner help`
- "What does /forecast-calibration-journal-planner do?"
- "What does this skill do?"
- "Explain the Forecast Calibration Journal Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. past predictions with probabilities
2. outcomes known
3. journal format preference

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Log each prediction with probability, date, and resolution.
2. Score calibration in buckets: 50s, 60s, 70s, 80s, 90s.
3. Name one bias pattern to correct next month.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FORECAST CALIBRATION JOURNAL PLANNER RESULT
Journal entries: <...>
Calibration buckets: <...>
Bias pattern: <...>
Correction rule: <...>
```

## Honesty rules

- Never edit old predictions after outcomes are known; the journal only works if entries stay frozen.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Twenty past predictions: ten at 70 percent with 5 correct, ten at 90 percent with 8 correct.

Output:

```
FORECAST CALIBRATION JOURNAL PLANNER RESULT
Journal entries: Entries frozen with dates and probabilities as made.
Calibration buckets: 70 percent bucket hit 50 percent: overconfident. 90 bucket hit 80: slightly over.
Bias pattern: Bias: overconfidence on familiar topics.
Correction rule: Correction: shave 10 points off first instinct probabilities this month.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

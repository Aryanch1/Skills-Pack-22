---
name: Corporate Event Forecast Tracker Planner
description: "Tracks forecasts for corporate events like product launches, earnings dates, and leadership changes with evidence updates over time. Trigger with /corporate-event-forecast-tracker-planner, or in plain words such as use Corporate Event Forecast Tracker Planner for this. Help trigger: /corporate-event-forecast-tracker-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Corporate Event Forecast Tracker Planner

Author: Aryanmouli Cherupalli

Theme: Prediction Markets and Event Contract Literacy 2027

Tracks forecasts for corporate events like product launches, earnings dates, and leadership changes with evidence updates over time.

## How to trigger this skill

**Command style**

- `/corporate-event-forecast-tracker-planner`
- `/corporate-event-forecast-tracker-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Corporate Event Forecast Tracker Planner for this"
- "Tracks forecasts for corporate events like product launches, earnings dates, and leadership changes with evidence updates over time."
- "Run /corporate-event-forecast-tracker-planner on my details"

**Help style** - hear what this skill does without running it:

- `/corporate-event-forecast-tracker-planner help`
- "What does /corporate-event-forecast-tracker-planner do?"
- "What does this skill do?"
- "Explain the Corporate Event Forecast Tracker Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. event being tracked
2. evidence sources
3. current estimate

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Log the starting estimate with date and evidence.
2. Add evidence updates that move the estimate, each dated.
3. Review accuracy after the event resolves.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CORPORATE EVENT FORECAST TRACKER PLANNER RESULT
Starting estimate: <...>
Evidence log: <...>
Current estimate: <...>
Post event review: <...>
```

## Honesty rules

- Never use or seek nonpublic inside information for forecasts; public evidence only.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tracking a phone launch month. Evidence: supplier reports, past launch pattern September, current estimate 60 percent September.

Output:

```
CORPORATE EVENT FORECAST TRACKER PLANNER RESULT
Starting estimate: Starting estimate 60 percent September, logged with date.
Evidence log: Supplier report added as dated evidence, estimate held.
Current estimate: Current estimate unchanged until stronger public evidence.
Post event review: Review after launch: compare estimate path to outcome.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

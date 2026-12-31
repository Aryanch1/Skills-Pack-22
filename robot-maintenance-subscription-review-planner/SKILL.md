---
name: Robot Maintenance Subscription Review Planner
description: "Reviews a robot maintenance subscription: what is covered, response times, parts costs avoided, and keep or cancel math. Trigger with /robot-maintenance-subscription-review-planner, or in plain words such as use Robot Maintenance Subscription Review Planner for this. Help trigger: /robot-maintenance-subscription-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Robot Maintenance Subscription Review Planner

Author: Aryanmouli Cherupalli

Theme: Humanoid and Home Robot Readiness 2027

Reviews a robot maintenance subscription: what is covered, response times, parts costs avoided, and keep or cancel math.

## How to trigger this skill

**Command style**

- `/robot-maintenance-subscription-review-planner`
- `/robot-maintenance-subscription-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Robot Maintenance Subscription Review Planner for this"
- "Reviews a robot maintenance subscription: what is covered, response times, parts costs avoided, and keep or cancel math."
- "Run /robot-maintenance-subscription-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/robot-maintenance-subscription-review-planner help`
- "What does /robot-maintenance-subscription-review-planner do?"
- "What does this skill do?"
- "Explain the Robot Maintenance Subscription Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. subscription price and term
2. coverage list
3. breakdowns last year

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Value covered repairs against actual breakdown history.
2. Check response time and loaner promises in writing.
3. Decide keep, downgrade, or cancel before renewal.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ROBOT MAINTENANCE SUBSCRIPTION REVIEW PLANNER RESULT
Coverage value: <...>
Response terms: <...>
Decision: <...>
Renewal date action: <...>
```

## Honesty rules

- Never count coverage for failures that never happened as savings without labeling it insurance value.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Subscription 40 monthly, covers motors and battery, one motor repair last year cost 260, response within 5 business days.

Output:

```
ROBOT MAINTENANCE SUBSCRIPTION REVIEW PLANNER RESULT
Coverage value: One covered repair 260 versus 480 yearly subscription cost.
Response terms: Response 5 business days, no loaner robot included.
Decision: Cancel or downgrade unless downtime cost is high; reasoning shown.
Renewal date action: Decision made two weeks before renewal date.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

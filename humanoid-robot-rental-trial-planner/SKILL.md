---
name: Humanoid Robot Rental Trial Planner
description: "Plans a humanoid robot rental trial at home or work: tasks to test, success measures, supervision rules, and a buy or return decision date. Trigger with /humanoid-robot-rental-trial-planner, or in plain words such as use Humanoid Robot Rental Trial Planner for this. Help trigger: /humanoid-robot-rental-trial-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Humanoid Robot Rental Trial Planner

Author: Aryanmouli Cherupalli

Theme: Humanoid and Home Robot Readiness 2027

Plans a humanoid robot rental trial at home or work: tasks to test, success measures, supervision rules, and a buy or return decision date.

## How to trigger this skill

**Command style**

- `/humanoid-robot-rental-trial-planner`
- `/humanoid-robot-rental-trial-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Humanoid Robot Rental Trial Planner for this"
- "Plans a humanoid robot rental trial at home or work: tasks to test, success measures, supervision rules, and a buy or return decision date."
- "Run /humanoid-robot-rental-trial-planner on my details"

**Help style** - hear what this skill does without running it:

- `/humanoid-robot-rental-trial-planner help`
- "What does /humanoid-robot-rental-trial-planner do?"
- "What does this skill do?"
- "Explain the Humanoid Robot Rental Trial Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. rental terms offered
2. tasks to test
3. who supervises

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pick three test tasks with pass or fail measures.
2. Set supervision rules: who watches, when it runs alone, stop method.
3. Set decision date and total cost cap before the trial starts.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HUMANOID ROBOT RENTAL TRIAL PLANNER RESULT
Test tasks: <...>
Success measures: <...>
Supervision rules: <...>
Decision date: <...>
```

## Honesty rules

- Never leave a trial robot unsupervised around children, pets, or stairs against maker guidance.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Rental 2 weeks, tasks: laundry folding, table clearing, grocery unpacking. Two adults at home, one dog.

Output:

```
HUMANOID ROBOT RENTAL TRIAL PLANNER RESULT
Test tasks: Three tasks tested on separate days, each timed.
Success measures: Pass: completes task with under two human rescues.
Supervision rules: Adult present during all runs; dog in another room.
Decision date: Decision on day 13; total rental cost cap written before start.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

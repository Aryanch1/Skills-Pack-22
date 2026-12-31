---
name: Home Robot Task Fit Audit Planner
description: "Audits which household tasks a home robot could realistically take in 2027: laundry folding, tidying, fetching, and what stays human. Trigger with /home-robot-task-fit-audit-planner, or in plain words such as use Home Robot Task Fit Audit Planner for this. Help trigger: /home-robot-task-fit-audit-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Home Robot Task Fit Audit Planner

Author: Aryanmouli Cherupalli

Theme: Humanoid and Home Robot Readiness 2027

Audits which household tasks a home robot could realistically take in 2027: laundry folding, tidying, fetching, and what stays human.

## How to trigger this skill

**Command style**

- `/home-robot-task-fit-audit-planner`
- `/home-robot-task-fit-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Home Robot Task Fit Audit Planner for this"
- "Audits which household tasks a home robot could realistically take in 2027: laundry folding, tidying, fetching, and what stays human."
- "Run /home-robot-task-fit-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/home-robot-task-fit-audit-planner help`
- "What does /home-robot-task-fit-audit-planner do?"
- "What does this skill do?"
- "Explain the Home Robot Task Fit Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. household tasks and weekly time
2. home layout notes
3. budget range

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Score tasks on robot readiness, time saved, and failure cost.
2. Separate tasks robots do today from demo only tasks.
3. Rank a first task to trial when a robot is rented or bought.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
HOME ROBOT TASK FIT AUDIT PLANNER RESULT
Task scores: <...>
Ready today list: <...>
Demo only list: <...>
First trial task: <...>
```

## Honesty rules

- Never claim a robot can do a task shown only in edited demos; label readiness honestly.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tasks: laundry folding 3 hours weekly, tidying toys 2 hours, dishes 4 hours, cooking 7 hours. Two floor home.

Output:

```
HOME ROBOT TASK FIT AUDIT PLANNER RESULT
Task scores: Tidying and fetching score highest; cooking scores lowest.
Ready today list: Ready today: floor tidying of large objects, item fetching.
Demo only list: Demo only: full cooking and delicate dish handling.
First trial task: First trial: living room tidy before guests arrive.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

---
name: Elder Care Companion Robot Routine Planner
description: "Plans a companion robot routine for an elder living alone: reminders, video call help, fall alert limits, and family check in rhythm. Trigger with /elder-care-companion-robot-routine-planner, or in plain words such as use Elder Care Companion Robot Routine Planner for this. Help trigger: /elder-care-companion-robot-routine-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Elder Care Companion Robot Routine Planner

Author: Aryanmouli Cherupalli

Theme: Humanoid and Home Robot Readiness 2027

Plans a companion robot routine for an elder living alone: reminders, video call help, fall alert limits, and family check in rhythm.

## How to trigger this skill

**Command style**

- `/elder-care-companion-robot-routine-planner`
- `/elder-care-companion-robot-routine-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Elder Care Companion Robot Routine Planner for this"
- "Plans a companion robot routine for an elder living alone: reminders, video call help, fall alert limits, and family check in rhythm."
- "Run /elder-care-companion-robot-routine-planner on my details"

**Help style** - hear what this skill does without running it:

- `/elder-care-companion-robot-routine-planner help`
- "What does /elder-care-companion-robot-routine-planner do?"
- "What does this skill do?"
- "Explain the Elder Care Companion Robot Routine Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. elder daily routine
2. family contact preferences
3. health reminders needed

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set reminder times matched to the existing routine.
2. Plan video call and message help with one tap steps.
3. State plainly what the robot cannot do: lift, diagnose, replace family.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ELDER CARE COMPANION ROBOT ROUTINE PLANNER RESULT
Daily routine: <...>
Call help steps: <...>
Limits stated: <...>
Family rhythm: <...>
```

## Honesty rules

- Never present a companion robot as a medical device or a substitute for human care and emergency services.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Mother 78 lives alone, medicines morning and evening, daughter calls Sundays, hard of hearing.

Output:

```
ELDER CARE COMPANION ROBOT ROUTINE PLANNER RESULT
Daily routine: Reminders at 8am and 8pm with loud clear voice and screen text.
Call help steps: One tap video call button with daughter photo.
Limits stated: Limits: no fall detection guarantee, no medical advice, call emergency services for emergencies.
Family rhythm: Daughter keeps Sunday calls; robot adds weekday check in prompts.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

---
name: Robot Data Privacy Home Audit Planner
description: "Audits what a home robot records: cameras, microphones, maps of the home, cloud storage, and settings to limit collection. Trigger with /robot-data-privacy-home-audit-planner, or in plain words such as use Robot Data Privacy Home Audit Planner for this. Help trigger: /robot-data-privacy-home-audit-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Robot Data Privacy Home Audit Planner

Author: Aryanmouli Cherupalli

Theme: Humanoid and Home Robot Readiness 2027

Audits what a home robot records: cameras, microphones, maps of the home, cloud storage, and settings to limit collection.

## How to trigger this skill

**Command style**

- `/robot-data-privacy-home-audit-planner`
- `/robot-data-privacy-home-audit-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Robot Data Privacy Home Audit Planner for this"
- "Audits what a home robot records: cameras, microphones, maps of the home, cloud storage, and settings to limit collection."
- "Run /robot-data-privacy-home-audit-planner on my details"

**Help style** - hear what this skill does without running it:

- `/robot-data-privacy-home-audit-planner help`
- "What does /robot-data-privacy-home-audit-planner do?"
- "What does this skill do?"
- "Explain the Robot Data Privacy Home Audit Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. robot model features
2. account and app settings known
3. household privacy concerns

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List sensors and what each records and when.
2. Check where maps, video, and voice data are stored and for how long.
3. Set privacy settings: mic off schedules, camera covers, guest mode.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
ROBOT DATA PRIVACY HOME AUDIT PLANNER RESULT
Sensor inventory: <...>
Storage map: <...>
Privacy settings: <...>
Guest notice: <...>
```

## Honesty rules

- Never advise disabling safety sensors the robot needs to avoid people, pets, or stairs.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Tidying robot with camera and mic, cloud map storage, teenagers at home, guests often.

Output:

```
ROBOT DATA PRIVACY HOME AUDIT PLANNER RESULT
Sensor inventory: Camera maps rooms; mic listens for wake word; both listed with times.
Storage map: Maps stored in vendor cloud; retention setting located in app.
Privacy settings: Mic off at night, guest mode on during visits, teen bedrooms no go.
Guest notice: Guests told a robot camera is present before entering.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

---
name: Drone Service Pricing Package Planner
description: "Builds drone service packages with deliverables, flight time, turnaround, and travel limits, priced from the operator own cost notes. Trigger with /drone-service-pricing-package-planner, or in plain words such as use Drone Service Pricing Package Planner for this. Help trigger: /drone-service-pricing-package-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Drone Service Pricing Package Planner

Author: Aryanmouli Cherupalli

Theme: Drone Services Business and Aerial Content 2027

Builds drone service packages with deliverables, flight time, turnaround, and travel limits, priced from the operator own cost notes.

## How to trigger this skill

**Command style**

- `/drone-service-pricing-package-planner`
- `/drone-service-pricing-package-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Drone Service Pricing Package Planner for this"
- "Builds drone service packages with deliverables, flight time, turnaround, and travel limits, priced from the operator own cost notes."
- "Run /drone-service-pricing-package-planner on my details"

**Help style** - hear what this skill does without running it:

- `/drone-service-pricing-package-planner help`
- "What does /drone-service-pricing-package-planner do?"
- "What does this skill do?"
- "Explain the Drone Service Pricing Package Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. service types offered
2. time per job including travel and editing
3. cost notes and income goal

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Build three packages: basic, standard, premium with clear deliverables.
2. Price each from hours and costs the user gave, arithmetic shown.
3. Set travel radius and rush fees in writing.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DRONE SERVICE PRICING PACKAGE PLANNER RESULT
Packages: <...>
Price arithmetic: <...>
Travel and rush rules: <...>
Booking terms: <...>
```

## Honesty rules

- Never copy competitor prices as your own without checking your costs; show the math.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Real estate shoots take 1 hour on site, 1 hour editing, 30 minutes travel. Costs: insurance, batteries, software monthly 200. Goal 60 per working hour.

Output:

```
DRONE SERVICE PRICING PACKAGE PLANNER RESULT
Packages: Basic: 10 photos. Standard: photos plus video. Premium: plus twilight return.
Price arithmetic: Standard at 2.5 hours times 60 plus cost share, arithmetic shown.
Travel and rush rules: Travel included within 20 miles, rush 48 hour turnaround priced separately.
Booking terms: 50 percent booking deposit, weather reschedule free once.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

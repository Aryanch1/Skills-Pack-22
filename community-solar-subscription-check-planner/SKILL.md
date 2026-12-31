---
name: Community Solar Subscription Check Planner
description: "Checks a community solar subscription offer: discount rate, contract length, cancellation terms, and how credits appear on the bill. Trigger with /community-solar-subscription-check-planner, or in plain words such as use Community Solar Subscription Check Planner for this. Help trigger: /community-solar-subscription-check-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Community Solar Subscription Check Planner

Author: Aryanmouli Cherupalli

Theme: Solar Battery and Home Energy Independence 2027

Checks a community solar subscription offer: discount rate, contract length, cancellation terms, and how credits appear on the bill.

## How to trigger this skill

**Command style**

- `/community-solar-subscription-check-planner`
- `/community-solar-subscription-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Community Solar Subscription Check Planner for this"
- "Checks a community solar subscription offer: discount rate, contract length, cancellation terms, and how credits appear on the bill."
- "Run /community-solar-subscription-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/community-solar-subscription-check-planner help`
- "What does /community-solar-subscription-check-planner do?"
- "What does this skill do?"
- "Explain the Community Solar Subscription Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. offer discount percent
2. contract term and exit fees
3. utility bill format

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Verify how credits and subscription charges appear on the bill.
2. Compute expected net saving from user numbers, arithmetic shown.
3. Flag auto renewal, exit fees, and credit expiry rules.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
COMMUNITY SOLAR SUBSCRIPTION CHECK PLANNER RESULT
Bill mechanics: <...>
Net saving math: <...>
Contract flags: <...>
Decision checklist: <...>
```

## Honesty rules

- Never sign a subscription whose credits can expire unused or whose exit fees erase the discount, without flagging it plainly.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Offer: 10 percent discount on credits, 20 year term, exit fee after year one, credits expire after 12 months.

Output:

```
COMMUNITY SOLAR SUBSCRIPTION CHECK PLANNER RESULT
Bill mechanics: Credits offset bill charges; subscription billed separately.
Net saving math: Net saving about 10 percent of credited amount if all credits used, math shown.
Contract flags: Flags: long term, exit fee, 12 month credit expiry.
Decision checklist: Decision only after confirming usage will consume credits monthly.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

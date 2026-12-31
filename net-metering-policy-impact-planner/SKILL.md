---
name: Net Metering Policy Impact Planner
description: "Explains how net metering rules affect solar value: export credit rate, time of use windows, and battery value under the user stated policy. Trigger with /net-metering-policy-impact-planner, or in plain words such as use Net Metering Policy Impact Planner for this. Help trigger: /net-metering-policy-impact-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Net Metering Policy Impact Planner

Author: Aryanmouli Cherupalli

Theme: Solar Battery and Home Energy Independence 2027

Explains how net metering rules affect solar value: export credit rate, time of use windows, and battery value under the user stated policy.

## How to trigger this skill

**Command style**

- `/net-metering-policy-impact-planner`
- `/net-metering-policy-impact-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Net Metering Policy Impact Planner for this"
- "Explains how net metering rules affect solar value: export credit rate, time of use windows, and battery value under the user stated policy."
- "Run /net-metering-policy-impact-planner on my details"

**Help style** - hear what this skill does without running it:

- `/net-metering-policy-impact-planner help`
- "What does /net-metering-policy-impact-planner do?"
- "What does this skill do?"
- "Explain the Net Metering Policy Impact Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. utility export credit rules given
2. usage pattern by time of day
3. solar production estimate

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Compare export credit to retail import price from user numbers.
2. Match production hours to usage hours to value self consumption.
3. Show how a battery changes value under these rules.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
NET METERING POLICY IMPACT PLANNER RESULT
Export versus retail: <...>
Self consumption value: <...>
Battery effect: <...>
Policy risk note: <...>
```

## Honesty rules

- Never state policy rules as fact without the user utility documents; rules change and vary by state.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Export credit 4 cents per kWh, retail price 18 cents, family away daytime, production estimate 1000 kWh monthly.

Output:

```
NET METERING POLICY IMPACT PLANNER RESULT
Export versus retail: Exported power earns 4 cents versus 18 cent retail: self use worth far more.
Self consumption value: Daytime absence means much production would export cheaply.
Battery effect: Battery shifts midday solar to evening use, raising value under this policy.
Policy risk note: Policy risk: export rates can be cut; do not bank on current rate forever.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

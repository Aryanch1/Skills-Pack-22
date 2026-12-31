---
name: News Vs Market Signal Check Planner
description: "Compares a news headline against prediction market movement to see whether the story is new information or already priced in. Trigger with /news-vs-market-signal-check-planner, or in plain words such as use News Vs Market Signal Check Planner for this. Help trigger: /news-vs-market-signal-check-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# News Vs Market Signal Check Planner

Author: Aryanmouli Cherupalli

Theme: Prediction Markets and Event Contract Literacy 2027

Compares a news headline against prediction market movement to see whether the story is new information or already priced in.

## How to trigger this skill

**Command style**

- `/news-vs-market-signal-check-planner`
- `/news-vs-market-signal-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use News Vs Market Signal Check Planner for this"
- "Compares a news headline against prediction market movement to see whether the story is new information or already priced in."
- "Run /news-vs-market-signal-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/news-vs-market-signal-check-planner help`
- "What does /news-vs-market-signal-check-planner do?"
- "What does this skill do?"
- "Explain the News Vs Market Signal Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. headline and time published
2. market price before and after
3. related markets

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Note price before the headline and movement after.
2. Check whether related markets moved the same way.
3. Judge: new information, confirmation, or noise.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
NEWS VS MARKET SIGNAL CHECK PLANNER RESULT
Price timeline: <...>
Related market check: <...>
Signal verdict: <...>
Follow up watch: <...>
```

## Honesty rules

- Never chase a headline after the market already moved; late reaction is the classic trap.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Headline about a candidate dropping out at 10am. Market moved from 30 to 55 percent by 10:15, related markets moved too.

Output:

```
NEWS VS MARKET SIGNAL CHECK PLANNER RESULT
Price timeline: Price jumped within 15 minutes of the headline.
Related market check: Related markets confirm the move is real, not one thin trade.
Signal verdict: Verdict: genuine new information, already priced by 10:15.
Follow up watch: Watch for official confirmation before treating 55 as settled.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.

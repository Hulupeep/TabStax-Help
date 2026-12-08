---
title: Join conversations about your angle
parent: Run outreach with the CRM
nav_order: 10
---

# Join conversations about your angle {% include badge-partial.html %}

HeyStax searches Bluesky, Reddit and X for fresh threads that match your campaign angles. Each one worth joining becomes a **Join?** card for @content-intelligence.

## Why it matters to you

Someone on Reddit asks exactly the question your product answers. By the time you see it, the thread is a week old.

A reply in the first two days lands. A reply after that is noise.

## How to do it

1. Put one LISTEN card on the stax. Each line is a saved search, for example: `LISTEN bluesky,reddit "policy sign-off" angle=schools until=2027-01-31`.
2. Every 30 minutes, plain code runs the searches. No model is used until a card exists.
3. It keeps threads from the last 48 hours and drops your own posts, suppressed authors and noise.
4. Each match becomes one **Join?** card. A Reddit card reminds the role to read the subreddit's rules.

| Daily cap | Bluesky | Reddit | X |
|---|---|---|---|
| Join? cards | 10 | 2 | 6 |

## X stays inside its budget

X search is off until you turn it on. All X reads share one budget, `x_daily_usd`, which defaults to $0.66 a day, about $20 a month. The first blocked call each day sends your Chief one card with the spend by source. A budget hit is a reason to look, not only a stop.

The listener is installed on the worker machine. It finds nothing until a LISTEN card exists and the Bluesky sign-in is added.

Now you can reply to the right thread while it is still warm.

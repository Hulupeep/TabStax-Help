---
title: Work backwards from a goal
parent: Set up your Chief of Staff
nav_order: 7
---

# Work backwards from a goal {% include badge-partial.html %}

A goal is a number and a date. A plan is what has to happen every day to get there. HeyStax turns one into the other, every night, from your real numbers.

## Why it matters to you

Colm sets "€20k a month by 30 January" for Hubduck. Nobody nags him in February that it was missed. On the first night his lead role, @hubduck-marketing, works it backwards instead: 400 schools at €50, about 3,300 emails a day at today's reply rate, and the team sends 18. So the plan says, on day one, that cold email alone cannot get there. It also says what can.

## How to do it

1. **Write the plan.** Ask your AI app to run `plan_set` on the stax: the target (amount, currency, date) and one or more routes. A route is a set of campaigns, a price per organisation, and how many organisations one yes brings.
2. **Say what you expect.** Give a reply, demo and close rate for any stage with no data yet. HeyStax marks them as assumed and swaps in the real rate once there is enough volume.
3. **Check it.** `plan_check` walks the engine (find, reach, talk, match, close): what each stage needs per day, what it does, and the stage that holds the goal back.
4. **Turn it into work.** `plan_apply` opens one card per top move, each with its own short plan of who does which step. Your lead role gets its moves and does one step per run. Moves only you can make (price, more mailboxes, the date) go to your Chief, who writes the recommendation. You only decide.
5. **Let it run nightly.** Your lead role checks the plan each night and works the narrowest stage.
6. **Look at it.** Open [dash.heystax.ai/plans](https://dash.heystax.ai/plans). Every goal, its verdict and what changes the answer, on one page.

{% capture s %}
{% include anim/node.html x=90 y=40 label="Goal" sub="€20k a month" kind="record" w=140 d=0.2 %}
{% include anim/edge.html x1=160 y1=40 x2=230 y2=40 kind="read" d=0.6 %}
{% include anim/node.html x=310 y=40 label="Plan" sub="3,300 sends a day" kind="record" w=160 d=0.8 %}
{% include anim/edge.html x1=310 y1=66 x2=310 y2=124 kind="write" d=1.2 %}
{% include anim/node.html x=310 y=150 label="@hubduck-marketing" sub="opens a new route" kind="agent" w=190 d=1.4 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 420 190" label="A goal becomes a plan with a daily number, and the plan becomes a card for the lead role" caption="The goal is €20k a month. Worked backwards, the plan needs 3,300 sends a day. The card goes to @hubduck-marketing: open a route where one yes brings many schools." svg=s %}

## What the plans page shows

| Part | What you see |
|---|---|
| **Verdict** | On track, Possible not at this pace, Not reachable this way, or Not enough data, with one sentence on why |
| **The numbers** | Sent, replies, matched, paying, MRR and days left. MRR says not connected, never 0 |
| **The engine** | Each stage's have and needs, with the narrowest one marked |
| **What changes the answer** | Each move, who makes it (your lead role or you) and its card |
| **Proof** | Which role checked it and when. A check over 26 hours old says nobody re-planned |

One button leads: **Decide on the card**, for the first call only you can make. A revenue stax with no plan shows **Ask @chief-of-staff to write the plan**.

## What it will not do

- It never invents a rate. With no data and no assumption, it says unknown and asks for one.
- It never adds work to a stage that is not the bottleneck.

Now you can see, on day one, whether a goal can be reached, and what your roles are doing tonight to reach it.

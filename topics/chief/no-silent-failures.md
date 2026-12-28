---
title: Hear about work that stopped
parent: Set up your Chief of Staff
nav_order: 10
---

# Hear about work that stopped

When a role stops picking up its cards, a launcher goes quiet, or a scheduled job leaves no receipt, HeyStax files one card for the right person. You hear about it once, not five times.

## Why it matters to you

On 7 December three Content Intelligence timers failed on every run for 23 hours. Nobody was told.

A red light you can fix. An empty queue that looks calm costs you a day.

## What HeyStax watches

| What stopped | When it counts | Who gets the card |
|---|---|---|
| A role with live workers and ready cards takes nothing | 60 minutes (15 for urgent cards) | Your Chief |
| Your Chief takes nothing, its own alarm cards included | 120 minutes | You |
| A launcher seen this week misses its window | Its schedule, plus grace, plus 15 minutes | You |
| A launcher registered but never seen | Once its first window passes | You |
| An alert to Telegram sits unsent | 15 minutes | Your Chief |

A heartbeat is not progress. A worker that is online but takes nothing still counts as stopped.

## One incident, one card

The same problem on day five is the same card as on day one. HeyStax rewrites the open card with the latest count. A new card opens only after you close the last one.

Telegram follows a ladder. You get one message per kind a day, and only when the card is yours, you have no Chief, or your Chief left its card unclaimed for 2 hours.

## Jobs on your own machine {% include badge-partial.html %}

A timer on your machine is a HeyStax routine. The machine only runs it and leaves a receipt.

1. Wrap the job: `heystax routine exec <routine> -- <your command>`.
2. It ends the run as ok, empty or failed, inside the routine's time limit.
3. A slot with no receipt is a missed slot, and HeyStax cards it.
4. Run `heystax routine doctor --stax <id> --fix` to repair a missed one. It finds the timer the routine names, asks why it stopped, and restarts or wraps it. Each finding goes on the routine's alert card.
5. A job that keeps failing the same way messages you once. Then it stays quiet, with one reminder every 6 hours, and sends one more message when it recovers. Every run still leaves its receipt.

These are in the repo CLI, not on npm yet. Run `heystax update` to get them. The doctor needs 0.22.0.

{% capture s %}
{% include anim/node.html x=80 y=50 label="Timer" sub="no receipt" kind="agent" w=130 d=0.2 %}
{% include anim/edge.html x1=145 y1=50 x2=215 y2=50 kind="write" d=0.6 %}
{% include anim/node.html x=300 y=50 label="One card" sub="day 1 ... day 5" kind="action" w=150 d=1.0 %}
{% include anim/edge.html x1=300 y1=76 x2=300 y2=130 kind="dispatch" d=1.4 %}
{% include anim/node.html x=300 y=156 label="Chief or you" kind="agent" w=150 d=1.8 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 420 200" label="A job with no receipt becomes one card that goes to the Chief or to you" caption="A timer leaves no receipt. HeyStax opens one card and keeps it current every day it stays broken. The card goes to your Chief, or to you when the Chief is the one that stopped." svg=s %}

Now you can trust a quiet board: if work stopped, there is a card that says so.

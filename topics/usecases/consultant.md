---
nav_exclude: true
---

# A consultant with three clients and two minutes

[← Back to Use Cases](index.md)

Aoife's pricing pack for **Brightline Lighting** must go in two minutes. In five she is on a call with a schools agency. Different people, different tabs, different questions.

## What Aoife sets up

One stax per client, each with its own mission, goal and next actions.

| | Brightline Lighting | Schools agency pilot |
|---|---|---|
| **Mission** | Price the new range so it sells | Win the pilot |
| **Goal** | Pricing pack signed off by Friday | Pilot scope agreed on this call |
| **Next Actions** | Export chart to slide 7. Send the summary with three bullets. | Open with a two-minute recap. Ask about scope limits. |

The TabStax extension saves each client's tabs with its stax: deck, dashboard, email thread, call link, agenda.

## The two-minute switch

1. In Brightline, she ticks off the last two next actions and sends the email.
2. She opens the **Schools agency pilot** stax. The call link, the agenda and her notes open together.
3. The first next action tells her how to open: a two-minute recap.
4. After the call she adds the agreed scope as the next action, then or later from Telegram.
5. She shares the pilot stax with her colleague @ben. He sees the same tabs and next actions, not a forwarded summary.
6. On the train she asks Claude what is left on Brightline. Claude reads the same stax over MCP. She pastes nothing.

{% capture s %}
{% include anim/plane.html x=20 y=80 w=440 h=100 label="Aoife's stax" %}
{% include anim/node.html x=240 y=40 label="Aoife" sub="two minutes" kind="person" w=130 d=0.2 %}
{% include anim/node.html x=130 y=145 label="Brightline" sub="pack sent, done" kind="stax" w=170 d=0.4 %}
{% include anim/node.html x=350 y=145 label="Schools pilot" sub="tabs + next action" kind="stax" w=170 d=0.6 %}
{% include anim/edge.html x1=190 y1=62 x2=140 y2=118 kind="write" d=0.9 %}
{% include anim/edge.html x1=340 y1=118 x2=290 y2=62 kind="read" d=1.4 %}
{% include anim/edge.html x1=350 y1=171 x2=350 y2=199 kind="read" d=1.9 %}
{% include anim/node.html x=350 y=225 label="@ben" sub="same tabs, same actions" kind="person" w=190 d=2.1 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 260" label="Aoife closes the Brightline stax, opens the Schools pilot stax, and @ben opens the same stax" caption="Aoife ticks off Brightline's last actions and sends the pack. She opens the Schools pilot stax, and its call link, agenda and first next action come back together. @ben opens the same stax and sees what she sees." svg=s %}

## Why it holds

**It is yours.** Each client's state sits in its own stax, not in Aoife's head or one chat app. **It travels:** the same stax opens in Chrome, Telegram and Claude.

## What works today

| Step | State |
|---|---|
| Stax, saved tabs, next actions | Works today |
| Mission and goal on a stax | Works today |
| Adding a next action from Telegram | Works today |
| Sharing a stax with an @handle | Works today |
| Reading the stax in Claude over MCP | Works today |

## Try it

1. [Create your first stax](../creating_your_first_stax).
2. [Run your stax from Telegram](../team-stax/telegram).
3. [Share it and assign by @handle](../team-stax/assigning-actions).

[← Back to Use Cases](index.md)

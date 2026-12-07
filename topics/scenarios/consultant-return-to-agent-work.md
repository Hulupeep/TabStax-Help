---
title: Consultant returns to agent work
parent: Scenarios
nav_order: 3
scenario_state: partly
---

# Back after four days, the question still waiting

{% include badge-partial.html %}

**Cast:** Alex, a fractional CTO. @pilot-builder, a builder role that Claude Code works on Alex's laptop. The stax is **Pilot release**.

**Mission:** ship the client's release without losing data. **Goal:** release 2.0 live by Friday. **Next Action:** "Check the migration rollback plan", held by @pilot-builder.

## Before

Monday, 17:40. Alex has to fly to another client for four days. Claude Code is halfway through the rollback check. Last time, the question it asked sat in a chat he never scrolled back to.

## What happens

1. @pilot-builder marks the card **blocked**, waiting on Alex, and addresses its question to him: "The rollback script needs the old index name."
2. The HeyStax Telegram bot sends Alex that question.
3. Thursday, 09:10, at the airport. Alex replies in Telegram: "It was idx_orders_legacy." The reply lands on the card as a comment.
4. The listener on his laptop sees the card changed and picks it up. Before it starts, the worker reads the card's history: its own blocked note, then Alex's answer.
5. It finishes the check and reports **done** with the rollback commit link.
6. If Claude has used its week by then, the card passes to another worker of the same role, such as Codex, from the same branch.

{% capture s %}
{% include anim/node.html x=90 y=40 label="Alex" sub="person" kind="person" w=120 %}
{% include anim/node.html x=390 y=40 label="@pilot-builder" sub="Claude Code" kind="agent" w=150 d=0.2 %}
{% include anim/plane.html x=20 y=86 w=440 h=96 label="Pilot release" d=0.4 %}
{% include anim/node.html x=240 y=148 label="Check the rollback plan" sub="blocked, waiting on Alex" kind="action" w=230 d=0.6 %}
{% include anim/edge.html x1=390 y1=66 x2=300 y2=122 kind="write" d=1.0 %}
{% include anim/edge.html x1=180 y1=122 x2=90 y2=66 kind="dispatch" d=1.4 %}
{% include anim/edge.html x1=110 y1=66 x2=200 y2=122 kind="write" d=1.8 %}
{% include anim/edge.html x1=280 y1=122 x2=370 y2=66 kind="read" d=2.2 %}
{% include anim/trail.html x=20 y=218 when="Mon 17:40" who="@pilot-builder" agent="true" what="blocked: needs the old index name" d=2.6 %}
{% include anim/trail.html x=20 y=242 when="Thu 09:10" who="Alex" what="replied in Telegram: idx_orders_legacy" d=2.9 %}
{% include anim/trail.html x=20 y=266 when="Thu 09:24" who="@pilot-builder" agent="true" what="done, rollback commit linked" d=3.2 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 290" label="The worker blocks the card and asks Alex; Telegram brings him the question; his reply goes on the card; the worker reads it and finishes" caption="On Monday @pilot-builder blocks the card and addresses its question to Alex, and the HeyStax Telegram bot sends it to him. On Thursday his Telegram reply lands on the card. The worker reads the card's history, finishes the check and links the commit. The trail shows who did each step." svg=s %}

## Why it holds

It is yours. The question, the answer and the proof sit on Pilot release, not in Claude's chat memory. A different worker could pick up the same card and read the same history.

## What works today

| Step | State | Note |
|---|---|---|
| Mark a card blocked, waiting on a person | works today | action-plan-state |
| A question addressed to Alex reaches him in Telegram, and his reply comes back as a comment | works today | action-messages |
| The worker reads the card's history before it starts | works today | card-history |
| The listener picks the card up again after your answer | partly | cli-listen: runs from the repo, not npm |
| The card passes to another worker when one runs out | partly | worker-routing |
| A comment will wake a sleeping worker by push | planned | comment-wake |

{% include badge-planned.html %} Until a comment can wake a worker, keep its listener running, or start Claude Code and say "check your open work on Pilot release".

## Try it

1. Connect Claude Code as a worker of a role. See [Connect a worker to a role](../agents/connect-a-worker).
2. Give it a card that needs one fact from you. Let it block.
3. Answer from Telegram. See [Telegram](../team-stax/telegram).
4. Watch the card close with its proof, under the worker's name.

---
title: Wake your Chief on what changed
parent: Set up your Chief of Staff
nav_order: 11
---

# Wake your Chief on what changed

A decision packet is a short brief of what changed on a stax since your Chief last closed one: blocked cards, waits that fell due, stale claims. Your Chief answers each item once. Any brain can read it.

## Why it matters to you

On 8 December a cheap card run read 924,000 tokens to do one small job. Most of it was the same history, sent again on every call.

Your Chief does not need the whole world each time it wakes. It needs what moved.

## How it works

1. Your Chief takes a packet for a stax with `decision_packet_get`. Most urgent first, about 8,000 tokens, never more than 12,000.
2. Nothing changed? The packet says so, and your Chief makes no model call at all.
3. Your Chief gives every item one answer: assign, comment, unblock, escalate, park, close, defer with an owner and a trigger, ask for more, or no action with a reason.
4. It sends them all with `decision_packet_apply`. Answers are saved before anything runs, so a retry after a crash repeats nothing. A card that moved since the packet is refused.
5. It closes the packet with `decision_packet_ack`. That is refused while any item has no answer.

{% capture s %}
{% include anim/node.html x=60 y=50 label="What moved" sub="on the stax" kind="stax" w=100 d=0.2 %}
{% include anim/edge.html x1=110 y1=50 x2=130 y2=50 kind="read" d=0.6 %}
{% include anim/node.html x=180 y=50 label="Packet" sub="get, 8k tokens" kind="record" w=100 d=0.8 %}
{% include anim/edge.html x1=230 y1=50 x2=250 y2=50 kind="write" d=1.2 %}
{% include anim/node.html x=300 y=50 label="Answers" sub="apply, once" kind="agent" w=100 d=1.4 %}
{% include anim/edge.html x1=350 y1=50 x2=370 y2=50 kind="write" d=1.8 %}
{% include anim/node.html x=420 y=50 label="Close" sub="ack" kind="action" w=100 d=2.0 %}
{% include anim/edge.html x1=420 y1=76 x2=375 y2=150 cx=420 cy=150 kind="write" d=2.4 %}
{% include anim/node.html x=300 y=150 label="Ask for more" sub="kept pending" kind="note" w=150 d=2.6 %}
{% include anim/edge.html x1=225 y1=150 x2=180 y2=76 cx=180 cy=150 kind="read" d=3.0 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 190" label="What moved on the stax becomes a packet; the Chief answers every item once with apply, closes it with ack, and any item marked ask for more comes back in the next packet" caption="Your Chief reads only what moved. It answers every item once, then closes the packet. An item it needs more on stays pending and comes back next time. Nothing is answered twice." svg=s %}

The packet only shows what your Chief can already read. It grants nothing new.

## What each run cost

{% include badge-partial.html %} Runs from the repo CLI today.

A worker on CLI 0.9.3 or later sends its tokens and cost on `run_end`. A custom runner writes one line per model call to the file named in `HEYSTAX_USAGE_FILE`. A run that reports nothing shows as unknown, never zero.

Now you can let any brain run your Chief and know what each wake cost.

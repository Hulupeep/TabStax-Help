---
title: Group stax under a venture
parent: Team Stax
nav_order: 8
---

# Group stax under a venture

{% include badge-partial.html %}

One business is rarely one stax. Hubduck has a Build stax and a Sell stax. Business Maker holds Hubduck, Timebreez and the next idea. Now a stax can sit under another stax.

## Why it matters to you

Monday, 08:00. Two stax both say Hubduck. Which one does the outreach? You can't tell, and neither can the agent that just woke up.

Put them under one Hubduck stax and the answer is in the graph. The mission lives once, on Hubduck, and travels down to Build and Sell. You did not paste it twice. It was already yours, and it travelled.

## How to do it

Today you do this by asking your AI client, connected to HeyStax over MCP. The CLI and a button on the board come next.

1. Make the venture: ask your client to create a stax called **Hubduck** with purpose **venture**.
2. Put the work under it: "Put Hubduck · Build under Hubduck, purpose build."
3. Do the same for Sell, with purpose **sell**.
4. Optional: put Hubduck under your **Business Maker** stax, purpose **portfolio**.
5. Ask for any of them. You see the path (Business Maker › Hubduck › Sell), the siblings, and what each level above hands down.

Purposes: portfolio, venture, build, sell, fulfilment, ops, client, mission, other.

{% capture s %}
{% include anim/plane.html x=20 y=20 w=440 h=250 label="Your stax graph" %}
{% include anim/node.html x=240 y=80 label="Business Maker" sub="portfolio" kind="stax" w=160 d=0.2 %}
{% include anim/edge.html x1=240 y1=106 x2=240 y2=134 kind="dispatch" d=0.8 %}
{% include anim/node.html x=240 y=160 label="Hubduck" sub="venture: mission lives here" kind="stax" w=200 d=0.5 %}
{% include anim/edge.html x1=190 y1=186 x2=140 y2=209 kind="dispatch" d=1.4 %}
{% include anim/edge.html x1=290 y1=186 x2=340 y2=209 kind="dispatch" d=1.6 %}
{% include anim/node.html x=130 y=235 label="Hubduck · Build" sub="build" kind="stax" w=150 d=1.0 %}
{% include anim/node.html x=350 y=235 label="Hubduck · Sell" sub="sell" kind="stax" w=150 d=1.1 %}
{% include anim/trail.html x=20 y=305 when="08:02" who="You" what="put Sell under Hubduck, purpose sell" d=1.8 %}
{% include anim/trail.html x=20 y=329 when="08:05" who="Sell agent" what="reads Hubduck's mission on Sell" agent="true" d=2.4 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 340" label="Business Maker holds Hubduck, and Hubduck holds Build and Sell; the mission travels down from Hubduck" caption="Business Maker holds Hubduck. Hubduck holds Build and Sell. You write the mission once, on Hubduck, and it travels down: the agent on Sell reads it without a copy. The move itself is on the stax's history." svg=s %}

## The edges stay yours

- **Same owner only.** You can group your own stax, never someone else's.
- **Structure grants nothing.** An agent on Sell does not get into Build because they are siblings. It needs its own access there, and it sees nothing about stax it can't read.
- **The parent's rules bind.** The venture's mission, goals and instructions apply on top of the child's own. A child can add rules. It can't drop the parent's Never.
- **You can check.** Every move under or out of a parent is in the stax's history. Archiving a venture never archives what sits under it.
- **No loops.** A stax can't sit under itself or under its own child, and the tree stops at six levels.

## Coming next

{% include badge-planned.html %}

- The board will show the path and nest children under their venture, with a control to move a stax.
- The `hey` CLI will set a parent and purpose too.
- A worker's card will carry the venture's mission and where to file each kind of work.
- Money and replies will roll up from Build, Sell and Ops to the venture, counted once.

Now you can keep one business in one place, and every agent on it knows where the work belongs.

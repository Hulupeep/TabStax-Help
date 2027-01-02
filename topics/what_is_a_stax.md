---
title: What is a stax?
parent: Getting Started
nav_order: 3
---

# What is a stax?

A **stax** is one named piece of work: why you are doing it, what done looks like, and who does what next. People and agents work it side by side.

## Why it matters to you

Two weeks away, then back. No scrolling through a chat. The stax says where you were and the one thing to do next.

## What's inside

| Part | What it is |
|---|---|
| **Mission** | Why this work exists |
| **Goal** | The result you can see when it is done |
| **Next actions** | Who does what next: one step each, with an owner |
| **People and agents** | Everyone on it, by `@handle`. Every change says who made it |
| **Tabs and links** | The pages for this work. The TabStax extension opens them in one click |
| **Breadcrumbs** | A trail of what happened, so coming back feels like a pause |
| **Priority** | Must, Should, Good or Meh: where it sits in your attention |

A bookmark says: here is a link you saved once. A stax says: here is where you were, and here is what's next.

A stax can also sit under another, like Build and Sell under one venture. {% include badge-partial.html %} [Group stax under a venture](team-stax/group-stax-under-a-venture)

## The same stax everywhere

{% capture s %}
{% include anim/node.html x=90 y=40 label="Terminal" sub='hey "review the PR"' kind="surface" w=160 d=0.2 %}
{% include anim/node.html x=390 y=40 label="Claude" sub="mark the first one done" kind="surface" w=160 d=0.4 %}
{% include anim/plane.html x=20 y=80 w=440 h=96 label="Your stax graph" d=0.6 %}
{% include anim/node.html x=240 y=138 label="API Migration" kind="stax" w=170 d=0.8 %}
{% include anim/edge.html x1=90 y1=66 x2=190 y2=118 kind="write" d=1.0 %}
{% include anim/edge.html x1=390 y1=66 x2=290 y2=118 kind="write" d=1.4 %}
{% include anim/edge.html x1=190 y1=158 x2=90 y2=190 kind="read" d=2.0 %}
{% include anim/edge.html x1=290 y1=158 x2=390 y2=190 kind="read" d=2.4 %}
{% include anim/node.html x=90 y=216 label="TabStax" sub="opens the tabs" kind="surface" w=160 d=2.2 %}
{% include anim/node.html x=390 y=216 label="Dashboard" sub="shows the priority" kind="surface" w=160 d=2.6 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 252" label="The terminal and Claude write to one stax; the TabStax extension and the dashboard read the same stax" caption="You add a next action from the terminal, and Claude marks one done. Both write to the same API Migration stax. The TabStax extension opens its tabs and the dashboard shows its priority, from that same stax. Nothing to copy across." svg=s %}

**Shared with you?** You get the same tabs and next actions. They can assign you one by `@handle`.

Now you can step back into any piece of work and know what to do next.

**Next:** [Creating your first stax](creating_your_first_stax) · [The HeyStax mental model](tabstax_mental_model) · [Surfaces](surfaces/)

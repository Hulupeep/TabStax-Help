---
title: Dashboard
parent: Surfaces
nav_order: 2
---

# See every stax at once on the dashboard

The HeyStax dashboard at [dash.heystax.ai](https://dash.heystax.ai) shows all your stax in one view, so you can pick which one to enter first.

## Why it matters to you

Fifteen projects in flight. Looking at all of them at once, you enter none. The dashboard sorts them and shows the one action that matters most.

## Two ways to look

| View | What it shows |
|---|---|
| **Attention blocks** | Drag each stax into a lane: **Must**, **Should**, **Good**, **Meh**. Each block shows open actions, who is assigned and when it was last active. A pink glow marks the most important action across all of them. |
| **Actions mode** | One column: the next action for each stax, in priority order. Tick one off and the next appears. |

{% capture s %}
{% include anim/node.html x=90 y=60 label="Dashboard" sub="you tick a card" kind="surface" w=140 d=0.2 %}
{% include anim/edge.html x1=160 y1=60 x2=250 y2=110 kind="write" d=0.6 %}
{% include anim/node.html x=320 y=110 label="Your stax" sub="one graph" kind="stax" w=140 d=0.9 %}
{% include anim/edge.html x1=320 y1=136 x2=90 y2=184 kind="read" d=1.3 %}
{% include anim/edge.html x1=320 y1=136 x2=240 y2=184 kind="read" d=1.4 %}
{% include anim/edge.html x1=320 y1=136 x2=400 y2=184 kind="read" d=1.5 %}
{% include anim/node.html x=90 y=206 label="TabStax extension" kind="surface" w=150 d=1.7 %}
{% include anim/node.html x=240 y=206 label="hey CLI" kind="surface" w=110 d=1.8 %}
{% include anim/node.html x=400 y=206 label="Your AI app" kind="surface" w=130 d=1.9 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 240" label="A tick on the dashboard writes to your stax, and the extension, the hey CLI and your AI app all read the same change" caption="You tick a card on the dashboard. It is written once, to your stax. The TabStax extension, the hey CLI and your AI app all read that same stax, so each sees the card as done. Shared cards carry the @handle of whoever is on them." svg=s %}

## More views

- [HQ](https://dash.heystax.ai/hq): your goals, what needs you and what your Chief did.
- [Mission universe](mission-universe): every mission as a planet around the revenue goal.
- **Launches**: what your roles sent ([Review what each launch sent](../crm/launch-review)).

## Archive a stax you are done with

Archiving keeps everything: actions, people, dates, records and history. The stax just leaves lists, the board, Today and the Telegram picker.

1. Open the stax you own and select **Archive**.
2. To find it again, open the **Archive** tab next to **Active**.
3. Select **Restore** to bring it back as it was.

Deleting a stax offers **Archive instead**. Only the owner can archive or restore. An AI app can do the same with `stax_archive` and `stax_restore`.

Now you can clear finished work out of sight without losing any of it.

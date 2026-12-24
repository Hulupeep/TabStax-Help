---
nav_exclude: true
---

# Mary goes back to acting

[← Back to Use Cases](index.md)

Mary acted in her twenties: small theatre, student films. Then came a job, bills and twenty years of not mentioning it.

She has 14 tabs open about acting classes and has booked none of them.

## The stax

Mary keeps one stax, **Return to Acting**, and shares it with Dara, a friend who will tell her the truth.

| | **Return to Acting** |
|---|---|
| **Mission** | Find out if I still have it, before I talk myself out of it. |
| **Goal** | One intro class done and one self-tape sent by the end of March. |
| **Next Action** | Email the studio near work and book the intro class. |

## What happens

1. **Save the tabs.** The TabStax extension saves the studio pages, a casting site and her monologue list as Return to Acting.
2. **One card in the Must lane.** "Email the studio" sits at the top.
3. **A date she can see.** She adds 31 March, the day the goal is due.
4. **A nudge from Dara.** Dara comments on the card: "Booked yet?"
5. **Close it from the phone.** The email goes on her lunch break. She replies `/done` in Telegram.
6. **Ask, do not hunt.** That evening she asks Claude, connected to HeyStax, "what is next on Return to Acting?" It answers from the stax: pick one monologue and print it.

{% capture s %}
{% include anim/node.html x=90 y=40 label="Mary" sub="14 tabs" kind="person" w=130 d=0.2 %}
{% include anim/node.html x=390 y=40 label="Dara" sub="same stax" kind="person" w=130 d=1.4 %}
{% include anim/plane.html x=20 y=96 w=440 h=100 label="Return to Acting" d=0.4 %}
{% include anim/edge.html x1=90 y1=66 x2=90 y2=96 kind="write" d=0.8 %}
{% include anim/node.html x=125 y=156 label="Email the studio" sub="Must, by 31 March" kind="action" w=160 d=1.0 %}
{% include anim/edge.html x1=390 y1=66 x2=390 y2=96 kind="write" d=1.7 %}
{% include anim/node.html x=350 y=156 label="Booked yet?" sub="Dara's comment" kind="note" w=150 d=1.9 %}
{% include anim/edge.html x1=125 y1=196 x2=125 y2=226 kind="write" d=2.4 %}
{% include anim/node.html x=125 y=252 label="/done in Telegram" sub="lunch break" kind="surface" w=170 d=2.6 %}
{% include anim/edge.html x1=350 y1=196 x2=350 y2=226 kind="read" d=3.0 %}
{% include anim/node.html x=350 y=252 label="Claude" sub="what is next?" kind="surface" w=150 d=3.2 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 290" label="Mary and Dara share one stax. Mary's card gets Dara's nudge, Mary closes it from Telegram, and Claude reads the stax to tell her what is next" caption="Mary puts one card on the Return to Acting stax and Dara nudges her on it. Mary closes it with /done in Telegram, then Claude reads the same stax and tells her the next step." svg=s %}

## After

When Mary sits down to "do something about acting", she does not search "acting classes near me" again. She opens the stax and moves one thing.

**It is yours.** The plan sits in her account, not in a chat she scrolled away from.

## What works today

| Step | State |
|---|---|
| Save and reopen the tabs with the TabStax extension; share the stax | live |
| Attention lanes (Must, Should, Good, Meh) | live |
| Goals and dates on a stax | live |
| Comments on a card | live |
| Reply `/done` in Telegram | live |
| Ask Claude or ChatGPT about the stax over MCP | live with your token; Claude.ai on the web is partial |

Now you can treat the dream like a plan, one step at a time.

[← Back to Use Cases](index.md)

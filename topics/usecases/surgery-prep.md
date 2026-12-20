---
nav_exclude: true
---

# Surgery in four weeks: one plan, not 3am worry

[← Back to Use Cases](index.md)

Claire goes in for surgery on 22 December. The pre-op sheet, the hospital portal, the insurer, her HR policy and a list of who minds the kids are spread across email, print-outs and a family WhatsApp. At 3am she wonders: did anyone confirm the lift home?

## The stax

Claire keeps one stax, **Surgery and recovery**, shared with her partner Tom and her sister Maeve.

| | |
|---|---|
| **Mission** | Claire goes in calm and comes home to a house that runs without her. |
| **Goal** | Every step before and after 22 December has a date and a name. |
| **Next Action** | Book the pre-op tests. Tell her manager the leave dates. Confirm the lift home. |

## What happens

1. **Save the tabs.** With the TabStax extension Claire saves the hospital portal, the pre-op sheet, the insurer, the HR policy and a shared "while I'm in hospital" doc as the stax.
2. **Put the dates in.** She asks Claude, connected to HeyStax, to add 22 December and the pre-op appointment as dates on the stax.
3. **Give each job a name.** In the family Telegram group she types `/t @tom confirm the lift home on the 23rd`. It lands on Tom's column.
4. **Close it from the phone.** Tom rings the hospital and replies `/done`. Claire sees it in the 8am list.
5. **Ask, don't search.** The night before, Claire asks Claude "what is still open for the surgery?" It answers from the cards.

{% capture s %}
{% include anim/node.html x=90 y=40 label="Claire" sub="adds the dates" kind="person" w=130 d=0.2 %}
{% include anim/node.html x=390 y=40 label="Claude" sub="what is still open?" kind="surface" w=160 d=0.4 %}
{% include anim/plane.html x=20 y=88 w=440 h=120 label="Surgery and recovery" d=0.6 %}
{% include anim/edge.html x1=90 y1=66 x2=110 y2=124 kind="write" d=1.0 %}
{% include anim/node.html x=110 y=150 label="22 December" sub="surgery" kind="record" w=140 d=1.2 %}
{% include anim/node.html x=330 y=150 label="Confirm the lift home" sub="@tom" kind="action" w=180 d=1.4 %}
{% include anim/edge.html x1=330 y1=236 x2=330 y2=176 kind="write" d=1.8 %}
{% include anim/node.html x=330 y=262 label="Telegram" sub="Tom replies /done" kind="surface" w=170 d=2.0 %}
{% include anim/edge.html x1=390 y1=66 x2=370 y2=124 kind="read" d=2.4 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 300" label="Claire's dates and Tom's job sit on one shared stax; Tom closes his job from Telegram and Claude answers what is still open from the same cards" caption="Claire puts the dates on the stax. Tom gets his job by name and closes it from Telegram. When Claire asks Claude what is still open, it reads the same cards. Nobody has to remember at 3am." svg=s %}

The medical decisions stay with her surgical team. The stax holds who does what, and when.

## Why it holds

**It is yours.** The plan sits in Claire's account, not in a chat thread that scrolls away. Tom and Maeve see the same cards she does.

## What works today

| Step | State |
|---|---|
| Save and reopen the tabs with the TabStax extension; share the stax | live |
| Add dates and next actions by asking Claude or ChatGPT over MCP | live with your token; Claude.ai on the web is partial |
| `/t @handle`, reply `/done` and the 8am list in Telegram | live |

## Try it

1. [Create your first stax](../creating_your_first_stax).
2. [Set up the Telegram bot](../team-stax/telegram).
3. [Connect Claude to your stax](../mcp-claude-code).

[← Back to Use Cases](index.md)

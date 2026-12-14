---
nav_exclude: true
---

# School admin for two parents, not one head

[← Back to Use Cases](index.md)

Niamh and Dev have a son, Rory, in second class. A trip to pay for by Friday. Tracksuit bottoms. A parent-teacher slot to book. It comes by app, email and a note in the school bag, and it all lands in Niamh's head.

## The stax

Niamh keeps one stax, **Rory: school this term**, shared with Dev.

| | |
|---|---|
| **Mission** | Rory has what he needs, and the load is shared. |
| **Goal** | Nothing for school is paid or bought on the morning it is due. |
| **Next Action** | One card per thing, with a name and a date. |

## What happens

1. **Save the tabs.** With the TabStax extension Niamh saves the school portal, the payment page and the term calendar as the stax.
2. **Catch it when it lands.** The trip note comes home. In their Telegram group she types `/t @dev pay for the class trip by Friday`. It lands on Dev's column.
3. **Close it from the phone.** Dev pays on his lunch break and replies `/done`.
4. **See the week.** Each morning at 08:00 the HeyStax Telegram bot sends the open list.
5. **Ask before the big day.** Before the school play, Niamh asks Claude, connected to HeyStax, "what is still open for Rory?" It answers from the cards.

{% capture s %}
{% include anim/node.html x=70 y=40 label="Niamh" sub="note in the bag" kind="person" w=120 d=0.2 %}
{% include anim/edge.html x1=130 y1=40 x2=200 y2=40 kind="write" d=0.6 %}
{% include anim/node.html x=290 y=40 label="Telegram" sub="/t @dev pay trip" kind="surface" w=170 d=0.9 %}
{% include anim/edge.html x1=290 y1=66 x2=290 y2=114 kind="dispatch" d=1.3 %}
{% include anim/node.html x=290 y=140 label="Pay the trip" sub="Dev, by Friday" kind="action" w=170 d=1.6 %}
{% include anim/edge.html x1=200 y1=140 x2=130 y2=140 kind="read" d=2.0 %}
{% include anim/node.html x=70 y=140 label="Dev" sub="/done at lunch" kind="person" w=120 d=2.3 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 400 180" label="Niamh sends the trip note to Telegram, it becomes a card on Dev, and Dev closes it" caption="Niamh types /t @dev in the family Telegram group. The trip becomes a card on Dev, due Friday. Dev pays at lunch and replies /done." svg=s %}

## After

Either parent sees what is open and who has it. Nobody sweeps old emails at 07:45.

**It is yours.** The term's admin sits in your account, not in one parent's memory.

## What works today

| Step | State |
|---|---|
| Save and reopen the tabs with the TabStax extension; share the stax | live |
| `/t @handle`, reply `/done` and the 8am list in Telegram | live |
| Ask Claude or ChatGPT about the stax over MCP | live with your token; Claude.ai on the web is partial |

Now you can hand half the school admin to the other parent, by name.

[← Back to Use Cases](index.md)

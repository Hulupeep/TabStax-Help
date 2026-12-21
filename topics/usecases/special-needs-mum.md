---
nav_exclude: true
---

# Aoife and the call from the school

[← Back to Use Cases](index.md)

Aoife is at the kitchen table, finally getting some work done, when the school rings. Her son Darragh had a hard morning in class. They want to meet tomorrow.

The school portal, his support plan, emails from the SENCO and the therapist, her notes from past meetings. Every call used to mean a fresh scramble.

## The stax

Aoife keeps one stax, **Darragh: School and Supports**, and shares it with her partner Rob.

| | **Darragh: School and Supports** |
|---|---|
| **Mission** | Darragh gets the support he was promised, and we walk in with the full record. |
| **Goal** | The sensory corner and shorter written tasks confirmed in place by the end of term. |
| **Next Action** | Ask the SENCO what has been put in place since the last meeting. |

## What happens

1. **One click, everything open.** The TabStax extension reopens the portal, the support plan, the SENCO thread and her meeting notes.
2. **The meeting on the stax.** She adds tomorrow, 09:30, as a date.
3. **Today's one card.** "Write down what happened this morning" goes in the Must lane.
4. **Rob takes his share.** He sees the same stax and adds "Bring the therapist's last report" for himself.
5. **From the school gate.** On her phone she sends `/status` to the HeyStax Telegram bot. It lists what is still open for her.

{% capture s %}
{% include anim/node.html x=90 y=40 label="Aoife" sub="kitchen table" kind="person" w=130 d=0.2 %}
{% include anim/node.html x=390 y=40 label="Rob" sub="same stax" kind="person" w=130 d=1.4 %}
{% include anim/plane.html x=20 y=96 w=440 h=100 label="Darragh: School and Supports" d=0.4 %}
{% include anim/edge.html x1=90 y1=66 x2=90 y2=96 kind="write" d=0.8 %}
{% include anim/node.html x=125 y=156 label="Write it down" sub="Must, today" kind="action" w=150 d=1.0 %}
{% include anim/edge.html x1=390 y1=66 x2=390 y2=96 kind="write" d=1.7 %}
{% include anim/node.html x=350 y=156 label="Bring the report" sub="for Rob" kind="action" w=150 d=1.9 %}
{% include anim/edge.html x1=240 y1=196 x2=240 y2=226 kind="read" d=2.4 %}
{% include anim/node.html x=240 y=252 label="/status in Telegram" sub="what is open for her" kind="surface" w=180 d=2.7 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 290" label="Aoife and Rob each add a card to one shared stax, and Aoife reads what is open for her from Telegram at the school gate" caption="Aoife and Rob each put a card on the same stax. At the school gate Aoife sends /status in Telegram and sees what is still open for her." svg=s %}

## After

She walks in with the full record. Rob read the same notes, not a garbled recap.

**It is yours.** What the school agreed sits in a stax she and Rob both see, not in one inbox.

## What works today

| Step | State |
|---|---|
| Save and reopen the tabs with the TabStax extension; share the stax | live |
| Attention lanes (Must, Should, Good, Meh) | live |
| Goals and dates on a stax | live |
| `/status` in Telegram | live |

Now you can take the school's call without the scramble.

[← Back to Use Cases](index.md)

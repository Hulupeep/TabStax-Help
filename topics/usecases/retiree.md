---
nav_exclude: true
---

# Mary starts a second act

[← Back to Use Cases](index.md)

Mary retired on Friday after 35 years in one job. By Wednesday her head is full of static: pension options, a health check, trips, a volunteer role, a course.

One day it is pensions. The next it is walking tours in Italy. Nothing moves.

## The stax

Mary keeps two stax. She shares **Foundations** with her daughter Sinead, and **Second Act** with her friend Joan.

| | **Foundations** | **Second Act** |
|---|---|---|
| **Mission** | Know what I can safely spend. | Make the next five years feel chosen. |
| **Goal** | Pension drawdown date booked, health check done. | Volunteering once a week by the end of the quarter. |
| **Next Action** | Confirm the pension meeting date. | Email the volunteer coordinator. |

## What happens

1. **Save the tabs.** With the TabStax extension she saves the pension portal, bank and health insurer as Foundations. The volunteer roles, a local course and her travel notes become Second Act.
2. **One next action each.** She adds one card per stax. Foundations goes in the Must lane.
3. **A nudge on the card.** Joan comments on the Second Act card: "Did you email them yet?" Mary sees it next time she opens the stax.
4. **Close it from the phone.** After the email goes, Mary replies `/done` in Telegram.
5. **Ask without hunting.** She asks Claude, connected to HeyStax, "what is next on Foundations?" It answers from the card.

## After

Mary opens one stax and moves one thing. Retirement is a plan, not an absence of work.

**You set the edges.**

{% capture s %}
{% include anim/node.html x=200 y=40 label="Mary" sub="one next step each" kind="person" w=160 d=0.2 %}
{% include anim/edge.html x1=170 y1=66 x2=110 y2=104 kind="write" d=0.6 %}
{% include anim/edge.html x1=230 y1=66 x2=290 y2=104 kind="write" d=0.8 %}
{% include anim/node.html x=100 y=130 label="Foundations" sub="pension, health" kind="stax" w=150 d=1.1 %}
{% include anim/node.html x=300 y=130 label="Second Act" sub="volunteering, course" kind="stax" w=150 d=1.3 %}
{% include anim/edge.html x1=100 y1=156 x2=100 y2=184 kind="read" d=1.7 %}
{% include anim/edge.html x1=300 y1=156 x2=300 y2=184 kind="read" d=1.9 %}
{% include anim/node.html x=100 y=210 label="Sinead" sub="sees Foundations" kind="person" w=150 d=2.2 %}
{% include anim/node.html x=300 y=210 label="Joan" sub="sees Second Act" kind="person" w=150 d=2.4 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 400 250" label="Mary shares Foundations with Sinead and Second Act with Joan; neither sees the other stax" caption="Mary keeps one next step on each stax. Sinead sees Foundations. Joan sees Second Act. Neither sees the other." svg=s %}

## What works today

| Step | State |
|---|---|
| Save and reopen the tabs with the TabStax extension; share the stax | live |
| Attention lanes (Must, Should, Good, Meh) | live |
| Comments on a card | live |
| Reply `/done` in Telegram | live |
| Ask Claude or ChatGPT about the stax over MCP | live with your token; Claude.ai on the web is partial |

Now you can turn "someday" into one next step you can see.

[← Back to Use Cases](index.md)

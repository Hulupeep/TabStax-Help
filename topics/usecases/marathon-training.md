---
nav_exclude: true
---

# Bill trains for his first marathon

[← Back to Use Cases](index.md)

Bill has decided: this year he runs a marathon. Not to look different. To prove he can.

By week three his plan is in one tab, shoe reviews in another, a form video on his phone. Every "I should train" starts with a hunt for the plan.

## The stax

Bill keeps one stax, **Marathon**, shared with his running friend Dee.

| | |
|---|---|
| **Mission** | Finish the race, and know I did the work. |
| **Goal** | Every long run in the 18-week plan is logged as done. |
| **Next Action** | Saturday: 5-mile long run, then 5 minutes of form drills. |

## What happens

1. **Save the tabs.** With the TabStax extension Bill saves the plan, his run log, his shoe shortlist and the form playlist as the stax. One click reopens them.
2. **One next action.** Each Sunday he adds the week's long run as a card, in the Must lane.
3. **Close it from the phone.** After the run he replies `/done` in Telegram.
4. **A friend on the card.** Dee leaves a comment on the card: "Added a link on knee-friendly strength work." Bill sees it next time he opens the stax.
5. **Ask without scrolling.** Bill asks Claude, connected to HeyStax, "what is my next run?" It answers from the card.

{% capture s %}
{% include anim/node.html x=90 y=48 label="Chrome" sub="plan, log, shoes" kind="surface" w=140 d=0.2 %}
{% include anim/node.html x=240 y=48 label="Telegram" sub="/done" kind="surface" w=140 d=0.4 %}
{% include anim/node.html x=390 y=48 label="Claude" sub="what is my next run?" kind="surface" w=140 d=0.6 %}
{% include anim/plane.html x=20 y=118 w=440 h=92 label="Marathon stax" d=0.8 %}
{% include anim/edge.html x1=90 y1=74 x2=190 y2=155 kind="read" d=1.0 %}
{% include anim/edge.html x1=240 y1=74 x2=240 y2=155 kind="write" d=1.2 %}
{% include anim/edge.html x1=390 y1=74 x2=290 y2=155 kind="read" d=1.4 %}
{% include anim/node.html x=240 y=172 label="Saturday: 5-mile long run" kind="action" w=220 h=34 d=1.6 %}
{% include anim/trail.html x=40 y=248 when="Sun 19:00" who="Bill" what="adds the week's long run" d=2.0 %}
{% include anim/trail.html x=40 y=272 when="Sat 10:05" who="Bill" what="/done in Telegram" d=2.4 %}
{% include anim/trail.html x=40 y=296 when="Sat 12:30" who="Dee" what="leaves a strength link" d=2.8 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 310" label="Chrome, Telegram and Claude all read and write the one card on Bill's Marathon stax, and the trail shows who did what" caption="Bill's plan, log and shoe list open from Chrome. He closes Saturday's run with /done in Telegram, asks Claude for the next run, and Dee's comment lands on the same card. The trail shows who did what, and when." svg=s %}

## After

When doubt creeps in, Bill opens one stax. The plan, the log and the next run are all there. He is not restarting. He is carrying on.

**It travels.** One card, three surfaces. Bill never copies his plan into a chat.

## What works today

| Step | State |
|---|---|
| Save and reopen the tabs with the TabStax extension; share the stax | live |
| Attention lanes (Must, Should, Good, Meh) | live |
| Reply `/done` in Telegram | live |
| Comments on a card | live |
| Ask Claude or ChatGPT about the stax over MCP | live with your token; Claude.ai on the web is partial |

Now you can lace up and know the next run without looking for it.

[← Back to Use Cases](index.md)

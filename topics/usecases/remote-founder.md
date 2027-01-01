---
nav_exclude: true
---

# Niamh switches rooms three times in one afternoon

[← Back to Use Cases](index.md)

Niamh runs a remote team. This afternoon she has a second call with an investor at 14:00, a final interview at 15:30 and the roadmap review at 17:00.

Each room wants a different story from the same company. Last month she opened the old roadmap in front of the investor.

## The stax

Niamh keeps one stax per room.

| Stax | Mission | Goal | Next Action |
|---|---|---|---|
| **Seed round** | Fund the next 18 months | A second meeting with the partner is booked | Lead with why now and traction |
| **Senior engineer hire** | Hire someone who can own the backend | The panel agrees a yes or no today | Read the scorecard before 15:30 |
| **Q3 roadmap** | Pick what we will not build | Three priorities agreed by the team | Bring the trade-offs, not the backlog |

## What happens

1. **Save the tabs.** With the TabStax extension each stax keeps its own tabs: the deck and metrics, the CV and scorecard, the roadmap doc and retro notes.
2. **Share each one with the right people.** Her co-founder Tomás is on Seed round. The panel is on the hire. The team is on the roadmap.
3. **Switch rooms.** At 15:25 she closes Seed round and opens the hire. Only those tabs, only that next action.
4. **Hand on from the phone.** After the pitch she types `/t @tomas send the metrics pack` in Telegram. It lands as a card with his name on it.
5. **Ask without scrolling.** Before 17:00 she asks Claude, connected to HeyStax, "what is open on Q3 roadmap?" It answers from the stax.

## After

{% capture s %}
{% include anim/plane.html x=20 y=20 w=440 h=110 label="Niamh's afternoon" %}
{% include anim/node.html x=88 y=85 label="Seed round" sub="14:00" kind="stax" w=126 d=0.2 %}
{% include anim/node.html x=240 y=85 label="Senior hire" sub="15:30" kind="stax" w=126 d=0.3 %}
{% include anim/node.html x=392 y=85 label="Q3 roadmap" sub="17:00" kind="stax" w=126 d=0.4 %}
{% include anim/edge.html x1=88 y1=111 x2=200 y2=174 kind="read" d=0.8 %}
{% include anim/edge.html x1=240 y1=111 x2=240 y2=174 kind="read" d=1.6 %}
{% include anim/edge.html x1=392 y1=111 x2=280 y2=174 kind="read" d=2.4 %}
{% include anim/node.html x=240 y=200 label="Niamh" sub="one room at a time" kind="person" w=160 d=0.6 %}
{% include anim/edge.html x1=180 y1=214 x2=120 y2=264 kind="write" d=1.2 %}
{% include anim/node.html x=100 y=290 label="Send the metrics pack" sub="@tomas, via Telegram" kind="action" w=180 d=1.3 %}
{% include anim/edge.html x1=420 y1=111 x2=400 y2=264 cx=450 cy=190 kind="read" d=2.8 %}
{% include anim/node.html x=380 y=290 label="Claude" sub="what is open on Q3?" kind="surface" w=160 d=3.0 %}
{% include anim/trail.html x=20 y=345 when="14:50" who="Niamh" what="/t @tomas send the metrics pack" d=1.4 %}
{% include anim/trail.html x=20 y=369 when="15:25" who="Niamh" what="closes Seed round, opens Senior hire" d=1.8 %}
{% include anim/trail.html x=20 y=393 when="16:55" who="Claude" what="answers from Q3 roadmap" agent="true" d=3.2 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 405" label="Niamh opens one stax per room, hands Tomás a card from Telegram, and asks Claude what is open on the roadmap" caption="Three stax, one per room: Seed round at 14:00, Senior hire at 15:30, Q3 roadmap at 17:00. Niamh opens one at a time. After the pitch she types /t @tomas in Telegram and the card lands with his name on it. Before 17:00 Claude answers what is open from the Q3 roadmap stax." svg=s %}

Niamh walks into each room with one story in her head. The other two wait in their stax.

**It travels.** The same next actions show in Chrome, in Telegram and in Claude. She pasted nothing.

## What works today

| Step | State |
|---|---|
| Save and reopen a stax's tabs with the TabStax extension; share the stax | live |
| `/t @handle` in Telegram adds a card for that person | live |
| Ask Claude or ChatGPT about the stax over MCP | live with your token; Claude.ai on the web is partial {% include badge-partial.html %} |

Now you can change rooms without carrying the last one in with you.

[← Back to Use Cases](index.md)

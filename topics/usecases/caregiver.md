---
nav_exclude: true
---

# Caregiver: your mum's admin, out of your head

[← Back to Use Cases](index.md)

Ronan is the "responsible child" for his mum, Nora. A letter about her pension arrives. A new prescription. A physio referral. Each one sends him hunting through portals, scans and a sibling WhatsApp thread full of opinions. His sister Cliona asks a question, and the answer is a 20-minute search.

## The stax

Ronan keeps one stax, **Mum: health and admin**, shared with Cliona.

| | |
|---|---|
| **Mission** | Mum is looked after, and nobody has to remember it all alone. |
| **Goal** | Every letter and appointment has a named owner within a day. |
| **Next Action** | One card per thing to do, with a name on it. |

## What happens

1. **Save the tabs.** With the TabStax extension Ronan saves the GP portal, the clinic portal, the medication sheet, the pension portal and a running notes doc as the stax. One click reopens them all.
2. **Catch it when it lands.** The pension letter arrives. In their Telegram group, with the HeyStax Telegram bot, Ronan types `/t @cliona call the pension office about the letter`. It lands on the stax, on Cliona's column.
3. **Know who has what.** `/who` lists everyone on the stax. Each card says who added it and who holds it.
4. **Close it from the phone.** Cliona makes the call and replies `/done`. Ronan sees it in the 8am list.
5. **Ask without searching.** Ronan asks Claude, connected to HeyStax, "what is open for Mum?" It reads the stax and answers from the cards.

{% capture s %}
{% include anim/plane.html x=20 y=85 w=440 h=110 label="Mum: health and admin" %}
{% include anim/node.html x=110 y=36 label="Ronan" sub="the letter lands" kind="person" w=130 d=0.2 %}
{% include anim/node.html x=370 y=36 label="Cliona" sub="on her phone" kind="person" w=130 d=0.4 %}
{% include anim/edge.html x1=150 y1=62 x2=200 y2=124 kind="write" d=0.8 %}
{% include anim/node.html x=240 y=150 label="Call the pension office" sub="@cliona" kind="action" w=210 d=1.1 %}
{% include anim/edge.html x1=290 y1=124 x2=340 y2=62 kind="dispatch" d=1.6 %}
{% include anim/edge.html x1=400 y1=62 x2=345 y2=150 cx=430 cy=120 kind="write" d=2.4 %}
{% include anim/edge.html x1=240 y1=176 x2=240 y2=209 kind="read" d=3.0 %}
{% include anim/node.html x=240 y=235 label="Claude" sub="what is open for Mum?" kind="surface" w=210 d=3.2 %}
{% include anim/trail.html x=20 y=290 when="09:10" who="Ronan" what="/t @cliona call the pension office" d=1.0 %}
{% include anim/trail.html x=20 y=314 when="11:40" who="Cliona" what="replied /done" d=2.6 %}
{% include anim/trail.html x=20 y=338 when="08:00" who="Ronan" what="sees it done in the 8am list" d=3.4 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 350" label="Ronan puts the pension letter on Cliona's column from Telegram, she closes it with /done, and Claude reads the same stax" caption="The letter lands. Ronan types /t @cliona in their Telegram group, and the card lands on the Mum stax with Cliona's name on it. Cliona makes the call and replies /done. At 08:00 Ronan sees it done, and Claude answers what is still open from the same cards." svg=s %}

Passwords stay in a password manager. They never go in the stax.

## After

The load is still heavy, but the hunt is gone. The next step and its owner are written down.

**It is yours.** The record of what was done for Nora sits in your account, not in a chat thread that scrolls away.

## What works today

| Step | State |
|---|---|
| Save and reopen the tabs with the TabStax extension; share the stax | live |
| `/t @handle`, `/who`, reply `/done` and the 8am list in Telegram | live |
| Ask Claude or ChatGPT about the stax over MCP | live with your token; Claude.ai on the web is partial {% include badge-partial.html %} |

Now you can answer your sister in ten seconds, from the cards.

[← Back to Use Cases](index.md)

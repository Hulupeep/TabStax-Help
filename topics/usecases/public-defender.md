---
nav_exclude: true
---

# Marcus has ten minutes before the judge

[← Back to Use Cases](index.md)

Los Angeles, 15:20, 38 degrees. Marcus, a public defender, sits in his car outside the courthouse with the laptop on the steering wheel.

At 15:30 he argues **People v. Ramirez**. This morning he was deep in Johnson and Flores. His browser is 40 tabs deep, and the DA's last email is somewhere in there.

## The stax

One stax per case. Each holds a Mission (why), a Goal (the result) and a Next Action (who does what next).

| Stax | Mission | Goal | Next Action |
|---|---|---|---|
| **Ramirez** | A fair result for a client who fears a strike | A continuance if the DA's offer has not moved | Raise the discovery still missing from 14 March |
| **Johnson (plea)** | A plea the client understands | Terms agreed in writing this week | Send the counter-offer to the DA |
| **Flores (bail review)** | Get Flores home to his kids | Bail reduced at Friday's hearing | Collect two employer letters |

## What happens

1. **Save the tabs.** The TabStax extension keeps the court portal, the motion draft, the DA thread and his visit notes on the Ramirez stax.
2. **Share it.** Dana, his paralegal, Luis, his investigator, and Claude over MCP all read the same stax.
3. **Hand on from the phone.** Leaving the jail, he types `/t @dana build the discovery timeline` in Telegram. It lands as a card with her name on it.
4. **Switch cases.** At 15:20 he opens Ramirez. Only those tabs, only that next action.
5. **Ask without scrolling.** "What is open on Ramirez?" Claude answers from the stax, with Dana's card marked done.

{% capture s %}
{% include anim/plane.html x=20 y=100 w=440 h=92 label="Ramirez stax" %}
{% include anim/node.html x=100 y=40 label="Marcus" sub="Telegram, 15:05" kind="person" w=150 d=0.2 %}
{% include anim/node.html x=380 y=40 label="Claude" sub="reads the stax" kind="agent" w=150 d=0.4 %}
{% include anim/node.html x=240 y=158 label="Next action" sub="discovery timeline" kind="action" w=180 d=0.6 %}
{% include anim/node.html x=240 y=236 label="@dana" sub="card done" kind="person" w=140 d=0.8 %}
{% include anim/edge.html x1=130 y1=66 x2=190 y2=132 kind="write" d=1.0 %}
{% include anim/edge.html x1=240 y1=184 x2=240 y2=210 kind="dispatch" d=1.5 %}
{% include anim/edge.html x1=290 y1=132 x2=350 y2=66 kind="read" d=2.0 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 270" label="Marcus adds a card from Telegram, Dana does it, Claude reads the result from the same stax" caption="Marcus writes one card from Telegram. It goes to @dana, who marks it done. Minutes later Claude reads the same Ramirez stax and tells him the timeline is ready. Nobody pasted anything." svg=s %}

## After

Marcus walks in hot, but not scattered. Johnson and Flores wait in their own stax, next action and all.

**It is yours, and it travels.** The case sits in his account, not in one chat window or one tired head.

## What works today

| Step | State |
|---|---|
| Save and reopen a stax's tabs with the TabStax extension; share the stax | live |
| `/t @handle` in Telegram adds a card for that person | live |
| Ask Claude or ChatGPT about the stax over MCP | live with your token; Claude.ai on the web is partial |

Now you can walk into the next room carrying only the case in front of you.

[← Back to Use Cases](index.md)

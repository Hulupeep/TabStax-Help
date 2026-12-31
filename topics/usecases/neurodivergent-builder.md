---
nav_exclude: true
---

# Five projects, one brain: the neurodivergent builder

[← Back to Use Cases](index.md)

Sam has five things in flight: a Chrome extension, a book edit, a small AI tool, a landing page test and a client retainer. Going deep is easy. Getting back in is what costs.

Every return used to start from zero: 30 tabs, a scrolled-away chat, and twenty minutes of "where was I?".

## How Sam sets it up

Each project is its own stax, with a Mission, a Goal and Next Actions. Three of the five:

| Stax | Mission | Goal | Next Action |
|---|---|---|---|
| Price tracker extension | Ship the side project | First 10 users by 1 February | Fix the save button on small screens |
| Book: chapter 4 | Finish the edit | Chapter 4 to the editor by Friday | Tighten the intro paragraph |
| Client retainer | Keep the client moving | Monthly report sent on the 1st | Draft the December summary |

## How a switch goes now

1. Sam closes the price tracker stax. The TabStax extension saves its tabs.
2. Sam opens **Book: chapter 4**. The manuscript, references and notes reopen.
3. The Next Action is waiting: "Tighten the intro paragraph". Sam starts there.
4. Away from the desk, Sam sends `/stax` to the HeyStax Telegram bot, switches to the book, and adds a thought with one line.
5. Sam asks ChatGPT what is open on the book. It reads the same stax over MCP. Nothing is pasted.
6. When the client work ends, Sam archives that stax. Nothing is lost, and it stops taking up space.

## The graph after

{% capture s %}
{% include anim/plane.html x=20 y=20 w=440 h=110 label="Sam's stax" %}
{% include anim/node.html x=95 y=82 label="Price tracker" sub="parked" kind="stax" w=130 d=0.3 %}
{% include anim/node.html x=240 y=82 label="Book: ch. 4" sub="open now" kind="stax" w=130 d=0.5 %}
{% include anim/node.html x=385 y=82 label="Retainer" sub="report on the 1st" kind="stax" w=130 d=0.7 %}
{% include anim/node.html x=95 y=214 label="TabStax" sub="tabs reopen" kind="surface" w=130 d=1.0 %}
{% include anim/node.html x=240 y=214 label="Telegram" sub="adds a thought" kind="surface" w=130 d=1.2 %}
{% include anim/node.html x=385 y=214 label="ChatGPT" sub="what is open?" kind="surface" w=130 d=1.4 %}
{% include anim/edge.html x1=95 y1=188 x2=240 y2=108 kind="read" d=1.7 %}
{% include anim/edge.html x1=240 y1=188 x2=240 y2=108 kind="write" d=1.9 %}
{% include anim/edge.html x1=385 y1=188 x2=240 y2=108 kind="read" d=2.1 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 250" label="Three of Sam's stax, with the TabStax extension, Telegram and ChatGPT all reaching the book stax" caption="Sam's projects wait side by side. When Sam opens the book, TabStax reopens its tabs, a Telegram line adds a thought to it, and ChatGPT reads what is open. All three touch the same stax." svg=s %}

## What works today

| Step | State |
|---|---|
| Save and reopen tabs with the TabStax extension | live |
| Mission, Goal and Next Actions in a stax | live |
| Switch stax and add actions from Telegram | live |
| Read a stax from ChatGPT over MCP | live |
| Archive and restore a stax | live |

You did not carry five projects in your head. Each one was waiting where you left it, and it was yours.

Now you can drop a project mid-thought and pick it up days later without the restart cost.

[← Back to Use Cases](index.md)

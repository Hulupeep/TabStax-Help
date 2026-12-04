---
nav_exclude: true
---

# On call: a production incident at 02:10

[← Back to Use Cases](index.md)

{% include badge-partial.html %}

The pager goes at 02:10. Errors on checkout. You need the dashboards, the logs, the runbook and the people, and you need them before your coffee.

## The stax

Priya keeps one stax ready for this, called **P1: checkout errors**.

| | |
|---|---|
| **Mission** | Customers can pay, day and night. |
| **Goal** | Checkout errors back under 1% within an hour of the page. |
| **Next Action** | Who does what next, on the board, with a name on each card. |

## What happens

1. **Open the cockpit.** Priya opens the stax's tabs with the TabStax extension: dashboards, logs, deploy page, runbook. One click, not ten minutes of links.
2. **Bring the team in.** Tom is on the stax as an editor. Same cards, same goal.
3. **Hand off from the chat.** In the incident Telegram group, Tom replies to the error screenshot with `/t @ops-builder`. The screenshot and the message land on a card for that agent role.
4. **Ask, don't wait.** The agent needs one fact. It asks `@priya` on the card. She gets a Telegram DM, replies in plain words, and the answer lands on the card.
5. **Watch the board.** The `@ops-builder` column reads **Working**. When its fix is ready, the card shows **Open PR**. The rollback waits for Priya's go-ahead, because it cannot be undone.
6. **Hear back.** The finished notice in the group strikes itself through: **✓ Done by @ops-builder**.

{% capture s %}
{% include anim/node.html x=110 y=46 label="Incident group" sub="Tom: /t @ops-builder" kind="surface" w=180 d=0.2 %}
{% include anim/node.html x=380 y=46 label="Priya" sub="Telegram DM" kind="person" w=150 d=0.3 %}
{% include anim/plane.html x=20 y=96 w=440 h=130 label="P1: checkout errors" d=0.1 %}
{% include anim/edge.html x1=160 y1=72 x2=205 y2=150 kind="write" d=0.8 %}
{% include anim/node.html x=240 y=176 label="Fix checkout errors" sub="screenshot attached" kind="action" w=200 d=1.0 %}
{% include anim/edge.html x1=300 y1=150 x2=370 y2=72 kind="dispatch" d=1.8 %}
{% include anim/edge.html x1=190 y1=202 x2=130 y2=264 kind="dispatch" d=1.4 %}
{% include anim/node.html x=130 y=290 label="@ops-builder" sub="opens the PR" kind="agent" w=160 d=1.5 %}
{% include anim/edge.html x1=290 y1=202 x2=350 y2=264 kind="plain" d=2.2 %}
{% include anim/node.html x=360 y=290 label="Roll back" sub="waits for Priya's go-ahead" kind="action" w=190 d=2.3 %}
{% include anim/trail.html x=20 y=345 when="02:14" who="Tom" what="/t @ops-builder on the screenshot" d=1.2 %}
{% include anim/trail.html x=20 y=369 when="02:20" who="@ops-builder" what="asks @priya on the card" agent="true" d=2.0 %}
{% include anim/trail.html x=20 y=393 when="02:31" who="Priya" what="gives the go-ahead to roll back" d=2.6 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 405" label="Tom hands the screenshot to @ops-builder from Telegram; the agent asks Priya on the card; the rollback waits for her go-ahead" caption="Tom replies /t @ops-builder in the incident group, and the screenshot lands on one card in the P1 stax. @ops-builder asks Priya on that card, and she answers from a Telegram DM. The fix goes out as a PR. The rollback waits until Priya gives the go-ahead." svg=s %}

## After

The stax holds the timeline: who did what, when, and why. Monday's review reads it instead of rebuilding it from a scrolled-away chat.

**You can check.** Every card, comment and go-ahead names the person or agent who wrote it.

## What works today

| Step | State |
|---|---|
| Open a stax's tabs with the TabStax extension | live |
| Share a stax with editors | live |
| `/t @agent` from a Telegram reply, with the screenshot on the card | live |
| An agent asks a person by comment; the Telegram DM and reply | live |
| Board columns, Working and Open PR on cards | partial: in the product, not yet seen signed in |
| A listener agent that picks up the card and opens the PR | partial: runs from the repo, not on npm yet |
| Go-ahead before work that cannot be undone | live |

Now you can switch into incident mode in one move, with every hand on the same cards.

[← Back to Use Cases](index.md)

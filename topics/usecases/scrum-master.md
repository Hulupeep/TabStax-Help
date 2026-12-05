---
nav_exclude: true
---

# Scrum master: a standup that runs without Dana

[← Back to Use Cases](index.md)

Dana runs standup for Team Falcon at 09:30. One morning she is sick. Without her the team freestyles: nobody opens the sprint goal, the bug filter is lost, and new starters stay quiet.

## The stax

One stax, **Falcon standup**, shared with the whole team.

| | |
|---|---|
| **Mission** | The team leaves standup knowing who unblocks whom. |
| **Goal** | Every blocker named at standup has an owner by 10:00. |
| **Next Action** | One card per blocker, with a name on it. |

## What happens

1. **Open the room.** Whoever runs standup opens the stax's tabs with the TabStax extension: the board, the sprint goal, today's bug filter, CI status.
2. **Know who is here.** In the team's Telegram group, `/who` lists everyone on the stax, people and agents, by handle.
3. **Turn a blocker into a card.** Leo says the staging deploy is stuck. Dana, from bed, types `/t @leo fix the staging deploy`. It lands on the stax, assigned to Leo, under her name.
4. **Hand the dull part to an agent.** A reply to the CI failure with `/t @falcon-builder` puts the log screenshot on a card for that agent role.
5. **Check after.** Tomorrow's standup starts from the cards, not from memory.

{% capture s %}
{% include anim/node.html x=90 y=40 label="Telegram group" sub="Team Falcon, 09:30" kind="surface" w=160 %}
{% include anim/node.html x=380 y=40 label="Dana" sub="sick, in bed" kind="person" w=130 d=0.3 %}
{% include anim/plane.html x=20 y=96 w=440 h=86 label="Falcon standup" d=0.6 %}
{% include anim/edge.html x1=315 y1=40 x2=170 y2=40 kind="dispatch" d=0.9 %}
{% include anim/edge.html x1=100 y1=66 x2=140 y2=122 kind="write" d=1.2 %}
{% include anim/edge.html x1=130 y1=66 x2=330 y2=122 kind="write" d=1.6 %}
{% include anim/node.html x=140 y=148 label="Fix staging deploy" sub="@leo" kind="action" w=170 d=1.5 %}
{% include anim/node.html x=345 y=148 label="CI failure, log on card" sub="@falcon-builder" kind="action" w=190 d=1.9 %}
{% include anim/trail.html x=20 y=212 when="09:34" who="Dana" what="/t @leo fix the staging deploy" d=2.4 %}
{% include anim/trail.html x=20 y=236 when="09:36" who="Leo" what="replies to the CI failure with /t @falcon-builder" d=2.8 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 252" label="Standup without Dana: blockers typed in the Telegram group become cards on the Falcon standup stax, one for Leo and one for the agent role" caption="Dana types one line from bed and the staging blocker becomes Leo's card. A reply to the CI failure becomes a card for @falcon-builder, with the log on it. Every card says who added it and who holds it." svg=s %}

## After

Standup is a stax, not a person. Anyone can run it.

**You can check.** Every card names who added it, who holds it and what changed.

## What works today

| Step | State |
|---|---|
| Share a stax; open its tabs with the TabStax extension | live |
| `/who` and `/t @handle` in a Telegram group | live |
| `/t @agent` from a reply, with the screenshot on the card | live |
| An agent role that picks the card up on its own | partial: its listener runs from the repo, not on npm yet |

Now you can be off sick and still have a standup that ends with owners.

[← Back to Use Cases](index.md)

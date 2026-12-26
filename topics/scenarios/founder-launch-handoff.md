---
title: Founder launch handoff
parent: Scenarios
nav_order: 1
scenario_state: partly
---

# A founder hands off a launch fix and sees the proof

{% include badge-partial.html %}

**Cast:** Mara, a founder. `@launch-builder`, a role on her stax, run by Codex on her laptop. The **Launch** stax.

## Before

A checkout release and a sales demo in the same afternoon. Launch's goal reads "Checkout takes payment before the 16:00 demo". Failed payments do not retry, and Mara has forty minutes.

## What happens

1. Mara writes one Next Action under that goal: "Fix failed-payment retry." Its check: done means the pull request is merged.
2. Her Codex listener, started once with `heystax listen --install --agent codex`, claims the card as `@launch-builder`.
3. Codex needs one fact: which decline message to show. It asks `@mara` on the card, with its recommendation.
4. Mara gets a Telegram DM between meetings. She replies in plain words. The answer lands on the card.
5. The listener pushes the card's own branch and opens the pull request. It never pushes main and never merges.
6. Mara reads the diff and merges. HeyStax checks the merge and closes the card with the proof.

## The graph after

{% capture s %}
{% include anim/node.html x=80 y=36 label="Mara" sub="founder" kind="person" w=120 %}
{% include anim/node.html x=400 y=36 label="@launch-builder" sub="Codex listener" kind="agent" w=140 d=0.8 %}
{% include anim/edge.html x1=80 y1=62 x2=190 y2=124 kind="write" d=0.4 %}
{% include anim/plane.html x=20 y=96 w=440 h=80 label="Launch stax" d=0.2 %}
{% include anim/node.html x=240 y=146 label="Fix payment retry" sub="check: PR merged" kind="action" w=180 d=0.6 %}
{% include anim/edge.html x1=400 y1=62 x2=300 y2=124 kind="read" d=1.0 %}
{% include anim/trail.html x=20 y=206 when="14:02" who="@launch-builder" agent="true" what="claimed it" d=1.4 %}
{% include anim/trail.html x=20 y=230 when="14:20" who="@launch-builder" agent="true" what="asked: which decline message?" d=1.8 %}
{% include anim/trail.html x=20 y=254 when="14:24" who="Mara" what="replied from Telegram" d=2.2 %}
{% include anim/trail.html x=20 y=278 when="15:05" who="@launch-builder" agent="true" what="opened the pull request" d=2.6 %}
{% include anim/trail.html x=20 y=302 when="15:40" who="Mara" what="merged. Check passed, card done" d=3.0 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 320" label="Mara writes one card with a merge check, the Codex listener claims it, asks one question, opens the pull request, and the card closes when Mara merges" caption="Mara writes one card on Launch, with a check: the pull request must be merged. The Codex listener claims it, asks her one question, and opens the pull request. She answers from Telegram and merges. The check passes and the card closes, with the question, the answer and the pull request on it." svg=s %}

## Why it holds

**You can check.** Before the demo, Mara opens Launch. The question, her answer and the pull request sit on one card, each signed by who did it. The Codex session is gone. The proof is not.

## What works today

| Step | State | Note |
|---|---|---|
| A card with a merged pull request as its check | works today | `verified-done` |
| A Codex listener claims the card as a role | partly | `cli-listen`: runs from the repo, not on npm yet |
| The agent asks on the card, Mara answers from Telegram | works today | `action-messages` |
| The listener pushes a branch and opens the pull request | partly | `cli-listen` |
| A comment wakes the role by push {% include badge-planned.html %} | planned | `comment-wake`. Today the listener is already waiting |

## Try it

1. [Connect a worker to a role](../agents/connect-a-worker), with `--agent codex`.
2. [Put a check on the card](../agents/asks-and-checks).
3. [Link Telegram](../team-stax/telegram) so the question reaches you.

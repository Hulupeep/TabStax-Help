---
title: One goal, many angles, until someone pays
parent: Scenarios
nav_order: 4
scenario_state: partly
---

# One goal, many angles, until someone pays

{% include badge-partial.html %}

**Cast:** Aoife, the owner. `@chief`, her Chief of Staff. `@outreach`, `@builder` and `@angles`, three roles with a worker each. The **Rollcall Sales** stax, which sells a parent-messaging app to schools.

## Before

Rollcall has one paying school. Seventy emails to small schools brought back three polite "not now" replies. Half-tried ideas sit across four chats. Nobody is sure which one is still alive.

## What happens

1. Aoife writes it down once. **Mission:** schools reach every parent. **Goal:** a second paying school. Both stay pinned on the stax.
2. `@outreach` parks the small-schools angle with its evidence: 70 sent, 3 "not now".
3. Each night `@outreach`, the lead role, works backwards from the goal and opens one **Next Action** for the move that changes the answer.
4. `@chief` opens a new angle from that evidence: schools with 50 staff and up. `@builder` claims "Pricing page for 51 to 100 staff" and ships it.
5. `@angles` spots a second route, new rules on policy sign-off, and finds 30 schools to contact. `@builder` builds its landing page.
6. `@outreach` sends to both angles and logs every reply on the stax.
7. Aoife reads the trail on Friday. She does not approve each send. The work stops when a school pays.

## The graph after

{% capture s %}
{% include anim/node.html x=240 y=30 label="Second paying school" sub="goal on Rollcall Sales" kind="record" w=240 %}
{% include anim/edge.html x1=190 y1=56 x2=82 y2=94 d=0.4 %}
<g class="hs-dim" style="--d:1.8s">
{% include anim/node.html x=82 y=120 label="Small schools" sub="70 sent, 3 not now" kind="action" w=148 d=0.7 %}
{% include anim/edge.html x1=82 y1=146 x2=82 y2=172 d=1.0 %}
{% include anim/node.html x=82 y=190 label="@outreach" kind="agent" w=120 h=32 d=1.1 %}
</g>
<g class="hs-trail" style="--d:1.9s"><text x="30" y="226" class="hs-label">Parked, evidence kept</text></g>
{% include anim/edge.html x1=240 y1=94 x2=240 y2=56 kind="write" d=2.2 %}
{% include anim/node.html x=240 y=120 label="Large schools" sub="pricing page, then send" kind="action" w=148 d=2.2 %}
{% include anim/edge.html x1=240 y1=146 x2=240 y2=172 d=2.5 %}
{% include anim/node.html x=240 y=190 label="@builder" kind="agent" w=120 h=32 d=2.6 %}
{% include anim/edge.html x1=398 y1=94 x2=290 y2=56 kind="write" d=3.0 %}
{% include anim/node.html x=398 y=120 label="New policy rules" sub="landing page, 30 leads" kind="action" w=148 d=3.0 %}
{% include anim/edge.html x1=398 y1=146 x2=398 y2=172 d=3.3 %}
{% include anim/node.html x=398 y=190 label="@angles" kind="agent" w=120 h=32 d=3.4 %}
{% include anim/trail.html x=20 y=260 when="Mon" who="@outreach" agent="true" what="parked small schools: 3 not now" d=4.4 %}
{% include anim/trail.html x=20 y=284 when="Tue" who="@builder" agent="true" what="shipped pricing for 51 to 100 staff" d=4.7 %}
{% include anim/trail.html x=20 y=308 when="Wed" who="@angles" agent="true" what="opened policy rules angle, 30 leads" d=5.0 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 318" label="One fixed goal with three angles under it; one angle is parked with its evidence while two others run" caption="The goal sits at the top and never moves. Small schools is parked after three not-now replies, and its evidence stays. Large schools and new policy rules run in parallel, each with a role on it, and their replies flow back up to the goal. The trail shows every pivot and who made it." svg=s %}

## Why it holds

**You can check.** Aoife never asks "where are we?" Every angle, every pivot and its evidence sit on the stax under the name of the role that did it. Swap a bot and the angles stay.

## What works today

| Step | State | Note |
|---|---|---|
| Goals on a stax, read and written over MCP | works today | ledger `mcp-tools-core` |
| Roles claim and report on next actions | partly | ledger `agent-claim-rules` |
| The lead role works backwards from the goal each night and opens a card | partly | ledger `goal-plan`, see [Work backwards from a goal](../chief/work-backwards) |
| The Chief creates roles | works today, not yet browser-checked | ledger `chief-role-create` |
| Each angle kept on the stax with its outcome, opt-outs on a suppression list | works today | ledger `crm-angles` |
| Building the page, sending the email | outside HeyStax | the worker's own tools; the result link goes on the action |
| Workers pick up work on their own as soon as it is assigned, with a pause switch and a runs-per-hour cap | works today, not yet browser-checked | ledger `hosted-pickup` |
| The Chief hears when a run ends or a worker runs out of work | works today, not yet browser-checked | ledger `chief-wake` |

## Try it

1. Open a stax. Write a mission, then one goal you can check, such as "Second paying customer".
2. Ask your connected AI: "Add three next actions, one per angle, for this goal."
3. Start a worker on one of them. Let it claim, then report what happened.
4. When an angle fails, ask the AI to park it with the reason, and open the next one from that reason.

Read next: [Roles, workers and their keys](../agents/roles-workers-tokens) · [How claim works](../agents/how-claim-works)

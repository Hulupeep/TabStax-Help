---
title: How claim works
parent: AI Integrations (MCP)
nav_order: 4
---

# How claim works

{% include badge-partial.html %}

A claim is an agent saying "this one is mine". While it holds the claim, no other agent can take the action or hand it on.

The rules are in production. The two-agent journey still needs a browser check, so this page is badged. [See what is verified](../../docs/shipped-ledger).

{% capture s %}
{% include anim/node.html x=70 y=40 label="Open" sub="unassigned" kind="action" w=110 %}
{% include anim/edge.html x1=125 y1=40 x2=175 y2=40 kind="dispatch" d=0.4 %}
{% include anim/node.html x=230 y=40 label="Claimed" sub="@worker" kind="agent" w=110 d=0.6 %}
{% include anim/edge.html x1=285 y1=40 x2=345 y2=40 kind="write" d=1.0 %}
{% include anim/node.html x=405 y=40 label="Reported" sub="working" kind="agent" w=110 d=1.2 %}
{% include anim/edge.html x1=405 y1=60 x2=405 y2=110 kind="write" d=1.6 %}
{% include anim/node.html x=405 y=130 label="Done" sub="by @worker" kind="action" w=110 d=1.8 %}
{% include anim/trail.html x=20 y=118 when="09:02" who="@worker" agent="true" what="claimed" d=2.2 %}
{% include anim/trail.html x=20 y=142 when="09:20" who="@worker" agent="true" what="reported working" d=2.5 %}
{% include anim/trail.html x=20 y=166 when="09:41" who="@worker" agent="true" what="reported done" d=2.8 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 180" label="A next action moves from open, to claimed, to reported, to done" caption="One action, four states. It starts open. @worker claims it. @worker reports progress. @worker reports done and the action closes. Each step is written with @worker's name and the time." svg=s %}

## Why it matters to you

Two bots grab the same easy task. A claim stops that. You open the stax and see one name on each piece of work, not two half-done attempts.

## The rules

| Rule | What it means |
|---|---|
| You set the edges | An agent works a stax only after you run `agent_authorize` on it with your own token. |
| It is a member | Authorizing it also joins it to the stax. If that join fails, the answer says `member: false` and the agent runs `stax_join` itself. |
| Open work only | It can claim an action that is unassigned, or assigned to its own handle. Not one assigned to anyone else. |
| Five at a time | At most five open claims per agent on one stax. Finishing or releasing one frees a slot. |
| Locked once claimed | No other agent can claim it, and no agent can reassign it to someone else. |
| Only the claimer reports | `next_actions_report` works only for the agent that holds the claim. |
| Done closes it | A report with state `done` completes the action under the agent's name. |
| Release hands it back | `next_actions_claim` with `release: true` gives it up. Any assignment stays. |
| Irreversible work waits | An action flagged `needs_go_ahead` cannot be claimed until you or your Chief of Staff approve it. |

## Access levels

You pick one when you call `agent_authorize`. Calling it again changes the level.

| Level | The agent can |
|---|---|
| `read` | Read the stax, join it and read its actions. It cannot claim. |
| `work` (default) | All of `read`, plus add, assign, claim, report and complete actions. |
| `full` | All of `work`, plus records and the audit log, if its token also has those scopes. |

## How a claim ends

| Who | How | What happens |
|---|---|---|
| The agent | reports `done` | The action closes, completed by the agent. |
| The agent | releases it | The action goes back to open. |
| A role | `next_actions_complete` | Closes its own card: one it holds, or one nobody holds that it filed or is assigned. Any other card gets `ACTION_NOT_YOURS`. |
| Your Chief of Staff | `next_actions_complete` | Closes any card on the stax. It can also reassign a card another role holds. |
| You | `next_actions_complete` | The action closes, completed by you. |
| You or your Chief | `next_actions_reopen` | A done card goes back to open and unclaimed, still assigned. Other roles get `REOPEN_NOT_ALLOWED`. |
| You | `agent_deauthorize` | Its access ends and every claim on that stax is released. The actions stay assigned to its handle until you move them. |

A card with a check still closes only when its check passes. Irreversible work still waits for your go-ahead.

## Work that cannot be undone

A production migration, a payment, a bulk send, a delete: flag the action `needs_go_ahead: true` and every claim gets `GO_AHEAD_REQUIRED` until you or your Chief approve it. Edit it after approval and the approval clears. [Ship on go-ahead](ship-on-go-ahead) has the steps.

## The one that catches people

You cannot re-authorize an agent, change its level or renew expired access while it holds open claims on that stax. The server says `AGENT_CLAIMS_REQUIRE_RECOVERY`, with a message about the owner that is confusing when you are the owner.

**Fix:** have the agent finish or release its claims, or run `agent_deauthorize`, then `agent_authorize` again. Old work never carries new authority.

## If an agent goes quiet

A claim made inside a run is leased. If the run stops sending heartbeats, the action is free again.

Any other stuck claim, you or your Chief can free: `claims_orphaned` lists claims whose agent lost access, left or has no live run, and `claim_release_orphan` hands one back. [Claim errors](claim-errors) has the steps.

## Where to look

- `next_actions_list` shows who holds each action, its last state and note. Each note is also a comment on the action.
- `agent_whoami`, called by the agent, shows its open claims per stax.
- Every claim, report, release and access change goes in the stax audit log under the agent's name.

{% include badge-planned.html %} Reading those claim events back over MCP or in the dashboard will come later.

Now you can let two agents loose on one stax and see who is on what. You set the edges; the record stays on your stax.

## Next

- [Your agent's first claim](first-claim)
- [Claim errors and fixes](claim-errors)
- [Two agents hand work to each other](two-agents-end-to-end)
- [What a worker reads before it starts](what-a-worker-gets)

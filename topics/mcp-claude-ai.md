---
title: Connect Claude
parent: AI Integrations (MCP)
nav_order: 1
---

# Connect Claude to your stax

Claude reads and writes your stax over MCP. Ask in plain words. The answer lands in your stax, not in a scrolled-away chat.

## Why it matters to you

You plan a launch with Claude on Tuesday. On Thursday the same next actions are in the `hey` CLI. You did not paste your context. It was already yours, and it travelled.

{% capture s %}
{% include anim/node.html x=160 y=40 label="Claude" sub="Tuesday" kind="surface" %}
{% include anim/plane.html y=100 h=100 d=0.2 %}
{% include anim/node.html x=150 y=160 label="Launch" sub="stax" kind="stax" w=130 d=0.4 %}
{% include anim/node.html x=340 y=160 label="Draft the FAQ" sub="next action" kind="action" w=140 d=0.8 %}
{% include anim/edge.html x1=215 y1=160 x2=270 y2=160 d=0.6 %}
{% include anim/edge.html x1=160 y1=66 x2=340 y2=134 cx=300 cy=60 kind="write" d=0.7 %}
{% include anim/node.html x=140 y=260 label="hey CLI" sub="Thursday" kind="surface" d=1.2 %}
{% include anim/node.html x=360 y=260 label="Dashboard" sub="any day" kind="surface" d=1.25 %}
{% include anim/edge.html x1=340 y1=186 x2=140 y2=234 kind="read" d=1.5 %}
{% include anim/edge.html x1=340 y1=186 x2=360 y2=234 kind="read" d=1.5 %}
{% include anim/trail.html x=20 y=310 when="Tue 10:02" who="You via Claude" what="added Draft the FAQ" d=2 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 320" label="Claude writes a next action to a stax on Tuesday, and the hey CLI and the dashboard read it later" caption="On Tuesday you ask Claude to add Draft the FAQ to your Launch stax. The action lands in the stax, not in the chat. On Thursday the hey CLI shows it, and so does the dashboard. The trail says you added it, through Claude." svg=s %}

## You need

- A HeyStax account on the **Pro** or **Trial** plan. MCP needs one of these.

## Connect it

**Claude.ai: sign in** {% include badge-partial.html %}

1. In Claude, add a connector with the address `https://dash.heystax.ai/api/mcp`.
2. Sign in to HeyStax and pick the role Claude works as. See [Connect a bot by sign-in](agents/connect-by-sign-in).
3. Type `List my stax`. Claude lists your stax by name.

Sign-in works on HeyStax's side. Nobody has added it from Claude.ai itself yet, so tell us how it goes.

**Claude Code: token.** Copy your token from **Settings, MCP** at [dash.heystax.ai](https://dash.heystax.ai), then follow [Connect to Claude Code](mcp-claude-code). It is one command.

## What to ask

| Say | Claude uses | What happens |
|---|---|---|
| "What are my stax?" | `stax_list` | Lists your stax |
| "Show next actions for WebApp" | `next_actions_list` | Lists the open actions on one stax |
| "Add 'Fix login bug' to WebApp" | `next_actions_add` | Adds a next action |
| "Mark the login bug as done" | `next_actions_complete` | Completes it |
| "Note that the code review is finished" | `next_actions_log` | Adds a note to the action |

Claude can also read and write goals, dates, people and records. See [what is live](../docs/shipped-ledger).

## If it goes wrong

| You see | Do this |
|---|---|
| `TOKEN_INVALID` | Copy the token again and re-add the connector |
| `PLAN_REQUIRED` | Start Pro or a trial at [dash.heystax.ai/billing](https://dash.heystax.ai/billing), then connect again |
| No tools show | Check your plan is active, then re-add the connector |

Now you can plan with Claude and find the plan waiting everywhere else.

---
title: Connect it to your bot
parent: Set up your Chief of Staff
nav_order: 3
---

# Connect your Chief to its bot

Your Chief is a role. A bot does the work: Grok Bot, ChatGPT, Claude Code or Codex. The bot calls HeyStax at `https://dash.heystax.ai/api/mcp` with a key.

## Why it matters to you

Swap the bot and the Chief stays. Its handle, grants and history belong to the role. Moving from Grok Bot to Claude Code next month loses nothing.

## Two connectors: one reads, one writes

{% capture s %}
{% include anim/node.html x=200 y=34 label="Your bot" sub="Grok Bot, ChatGPT" kind="agent" w=150 d=0.2 %}
{% include anim/edge.html x1=170 y1=60 x2=110 y2=104 kind="read" d=0.6 %}
{% include anim/edge.html x1=230 y1=60 x2=290 y2=104 kind="write" d=0.8 %}
{% include anim/node.html x=100 y=130 label="HeyStax (owner)" sub="your token" kind="surface" w=160 d=1.1 %}
{% include anim/node.html x=300 y=130 label="HeyStax (Chief)" sub="@chief-of-staff key" kind="surface" w=160 d=1.3 %}
{% include anim/edge.html x1=100 y1=156 x2=100 y2=190 kind="read" d=1.7 %}
{% include anim/edge.html x1=300 y1=156 x2=300 y2=190 kind="write" d=1.9 %}
{% include anim/node.html x=100 y=214 label="Reads every stax" kind="stax" w=160 d=2.2 %}
{% include anim/node.html x=300 y=214 label="Writes as the Chief" kind="action" w=160 d=2.4 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 400 250" label="The bot reads every stax through the owner connector and writes only through the Chief connector" caption="The owner connector reads across all your stax. The Chief connector, with the @chief-of-staff key, makes every write and every message, so each one shows the Chief's name." svg=s %}

A role key sees only the stax you granted it. The Chief's brief tells the bot which connector is which.

## Grok Bot

1. In the Chief's chat, ask it to add an MCP server named **HeyStax (Chief)** at `https://dash.heystax.ai/api/mcp`.
2. Set its header to `Authorization: Bearer` and the secret that holds the Chief's key.
3. Ask it to list its tools. You should see `next_actions_comment` and `role_create`.
4. Ask `agent_whoami` on the Chief connector. It answers `chief-of-staff`.

## ChatGPT

Add a connector with the same address and the Chief's key as the token. One connector is enough if the Chief runs only the stax you granted.

## Claude Code or Codex {% include badge-partial.html %}

In the Chief's folder, run `heystax connect`, paste the Chief's key and choose the stax. The folder becomes a worker of `@chief-of-staff`. See [Roles, workers and their keys](../agents/roles-workers-tokens.html).

## If it goes wrong

| You see | Do this |
|---|---|
| Cards say you made them | The bot wrote with your token. Point writes at the Chief connector |
| `TOKEN_INVALID` on the Chief connector | The key was replaced. Paste the new one into the secret |
| `Stax not found` | The Chief has no grant there. See [Let it work on your stax](stax-access.html) |
| No new tools | Remove and re-add the connector |
| A HeyStax tool is missing | A role key lists only the tools its job needs. The bot finds the rest with `tools_find` and runs them with `tool_run`. Or add `?profile=full` to the address |

Now you can change bots without changing who your Chief is.

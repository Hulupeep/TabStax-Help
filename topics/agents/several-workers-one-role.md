---
title: Run several workers under one role
parent: AI Integrations (MCP)
nav_order: 17
---

# Run several workers under one role

{% include badge-partial.html %}

One role, say your builder, can have several workers: Codex, Claude Code, Kimi, or a model on your own machine. When one runs out of quota or hangs, the card passes to another, and the try does not count against it.

The server side is live. Each listener runs from the repo CLI: run `heystax update` to get the latest.

## Why it matters to you

Thursday, 15:00. Claude has used its week. Before, the builder card it was halfway through sat there while the listener retried until the card showed Escalated.

Now Claude commits what it had, hands the card back, and sleeps until its quota resets. Codex picks the card up from the same branch.

## How to do it

1. Connect each CLI as a worker of the same role, one folder each. See [Connect a worker to a role](connect-a-worker).
2. For a slow local model, install its listener with `--speed slow`. It gets three times longer before it counts as stuck.
3. To change the limits, use `--idle-minutes` (default 45) and `--max-run-minutes` (default 240).
4. Leave it running. You do nothing when a worker runs out.

## When something goes wrong

| What happens | What the listener does | Counts as a failed try? |
|---|---|---|
| A worker hits its usage limit | Commits to the card's branch, hands the card back, sleeps until the reset (or an hour) | No |
| A worker goes quiet (no output, no file changes) for the idle limit | Stops the run, hands the card back | Yes |
| A worker runs past the max limit | Stops the run, hands the card back | Yes |
| A worker's run fails | Another worker of the role gets the card for 30 minutes, if one is listening | Yes |
| A worker lost the card mid-run | Pushes to a separate `-stale-` branch with no pull request | No |
| A worker's key, credit or sign-in fails | Hands the card back and sits out an hour. The note says the worker is broken, not the card | No |
| Three different cards fail in a row | The worker sits out an hour and shows as down. The role's other workers take the cards | Yes |

A stopped run opens no pull request: its branch waits for the next worker. A slow model that keeps writing is never stopped for being slow, but every run has a [token limit](bounded-runs). Every handback says why.

## Which worker gets a card

HeyStax offers each card to the worker with the best record on checked cards in the last 30 days.

| Rule | What it means for you |
|---|---|
| About 1 in 10 checked, low-risk cards go to a weaker worker | A card that needs your go-ahead, or has no check, always goes to the strongest |
| The card has waited more than 10 minutes | Any worker of the role can take it |
| A worker is out of quota, revoked or silent for 15 minutes | It is never chosen |
| The role has one worker | Nothing changes |

## One listener, several engines

You can also give one listener a list: Codex first, then Claude Code, then Kimi. If the first is out of quota or its sign-in fails, the same card goes to the next one at once, and the card gets a note.

1. Run `heystax update`.
2. Write an engines file: a name, the runtime (`codex`, `claude-code`, `agy` or `kimi`), its command, its models and who bills it. Keep keys in a separate `envFile`; they are never logged.
3. Start it with `heystax listen --engines <file.json>`.

When the listener starts, it tries each engine once. One that cannot start sits out on that machine only, and you get one alert naming it. It never marks the provider out for your other roles. An engine that is out waits for its reset, or an hour when the reset is unknown. A limit message that names a clock time, as Codex and Kimi do, counts as a known reset. An engine whose models are too small for the card is skipped. A listener never runs Opus or Fable from this file.

## Cheap first, frontier when needed

When a role has both a cheap worker (Kimi, Qwen) and a frontier one (Claude Code, Codex, Grok Bot), cheap work goes to the cheap worker. It reads the card and decides: do it, or comment `ESCALATE:` with why. Escalated cards, and cards that need your go-ahead, go to the frontier worker. Each role gets at most 20 frontier runs an hour by default, so spend stays bounded.

A cheap worker counts only while its listener is running.

{% capture s %}
{% include anim/node.html x=70 y=60 label="Card" sub="@builder" kind="action" w=110 d=0.2 %}
{% include anim/edge.html x1=125 y1=60 x2=205 y2=60 kind="dispatch" d=0.6 %}
{% include anim/node.html x=280 y=60 label="Kimi" sub="cheap worker" kind="agent" w=140 d=0.9 %}
{% include anim/edge.html x1=350 y1=60 x2=410 y2=60 kind="write" d=1.3 %}
{% include anim/node.html x=440 y=60 label="Done" kind="record" w=60 d=1.6 %}
{% include anim/edge.html x1=280 y1=86 x2=280 y2=150 kind="dispatch" d=2.0 %}
{% include anim/node.html x=280 y=176 label="Claude Code" sub="ESCALATE: needs judgment" kind="agent" w=200 d=2.3 %}
{% include anim/node.html x=70 y=176 label="Go-ahead card" kind="action" w=120 d=2.6 %}
{% include anim/edge.html x1=130 y1=176 x2=180 y2=176 kind="dispatch" d=2.9 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 220" label="Cheap work goes to the cheap worker; escalated and go-ahead cards go to the frontier worker" caption="A builder card goes to Kimi, the cheap worker, which finishes it. When Kimi comments ESCALATE with why, the card goes to Claude Code. A card that needs your go-ahead always goes to Claude Code." svg=s %}

Now you can put every model you pay for behind one role, and let the cheap one do the routine work.

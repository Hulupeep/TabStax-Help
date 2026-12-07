---
title: Run several workers under one role
parent: AI Integrations (MCP)
nav_order: 17
---

# Run several workers under one role

{% include badge-partial.html %}

One role, say your builder, can have several workers: Codex, Claude Code, Kimi, or a model running on your own machine. When one runs out of quota or hangs, the card passes to another, and the try does not count against it.

The server side is live. Each listener needs a rebuild to 0.6.0 before it hands work on.

## Why it matters to you

It is Thursday, 15:00. Claude has used its week. The builder card it was halfway through just sat there, and the listener kept retrying the same exhausted CLI until the card showed Escalated.

Now Claude commits what it had, hands the card back, and sleeps until its quota resets. Codex picks the card up from the same branch.

## How to do it

1. Connect each CLI as a worker of the same role, one folder each. See [Connect a worker to a role](connect-a-worker).
2. For a slow local model, install its listener with `--speed slow`. It gets three times longer before it counts as stuck.
3. To change the limits, use `--idle-minutes` (default 45) and `--max-run-minutes` (default 240).
4. Leave it running. You do nothing when a worker runs out.

## What happens when something goes wrong

| What happens | What the listener does | Does it count as a failed try? |
|---|---|---|
| A worker hits its usage limit | Commits its work to the card's branch, hands the card back, sleeps until the reset time it read (or an hour) | No |
| A worker goes quiet: no output, no file changes, for the idle limit | Stops the run and hands the card back | Yes, one try |
| A worker runs past the max limit | Stops the run and hands the card back | Yes, one try |
| A worker's run fails | The card goes to another worker of the role for the next 30 minutes, if one is listening. If it is the only one, it keeps the card. | Yes, one try |
| A worker lost the card while it was working | Pushes its work to a separate `-stale-` branch, with no pull request, so it never overwrites the worker that took over | No |

A slow model that keeps writing output or changing files is never stopped for being slow. Only silence or the max limit stops it.

You can check what each run did: every handback says why on the run, and the card keeps its branch.

## Which worker gets a card

When several workers of a role are listening, HeyStax offers each card to the one with the best record on checked cards in the last 30 days. A passed check counts for a worker. A failed one counts against it.

| Rule | What it means for you |
|---|---|
| Only checked, low-risk cards are used to try a weaker worker, about 1 in 10 | A card that needs your go-ahead, or has no check, always goes to the strongest |
| The card has waited more than 10 minutes | Any worker of the role can take it |
| A worker is out of quota, revoked or silent for 15 minutes | It is never chosen |
| The role has one worker | Nothing changes |

Now you can put every CLI you pay for behind one role. The work keeps moving when one runs out, and the one with the best checked record gets most of it.

---
title: See who runs each role, and on what
parent: AI Integrations (MCP)
nav_order: 18
---

# See who runs each role, and on what

{% include badge-partial.html %}

One role can have several brains behind it. The Agents page lists every role you own, the workers that run it, what each one does and the model it runs on. A brain on trial shows how it is doing.

## Why it matters to you

It is Tuesday, 09:40. Your Grok bill hit its weekly cap overnight. You moved the Chief's push wake to Hermes on the Minisforum, a local model that costs nothing per run.

Now one page shows it. @chief-of-staff, two workers. Grok Bot talks to you and runs the 4-hour pass. Hermes runs the push wake on gpt-oss:20b: 14 wakes handled, 1 that needed help, about $5.88 saved so far. HeyStax counted the runs itself.

## How to do it

1. Open the Agents page on dash.heystax.ai. The Chief is at the top.
2. Read each worker's line: what it does, its model, when it last ran.
3. A worker that says "Hasn't said what it does yet", or a brain that is missing, needs one line from you. Press **Copy the line for its brain** and paste it into that bot.
4. The bot calls `worker_profile_set` with its model, its part of the job and, if it knows it, its cost per run.
5. For a trial, the owner or the Chief sets the start and end dates on the trial worker, and a cost per run on the worker it replaces.

## What the trial numbers mean

| Number | Where it comes from |
|---|---|
| Handled | The trial worker's runs that ended done, inside the trial dates |
| Needed help | Its runs that stopped or expired, plus checks someone marked failed on its work |
| Est. saved | Handled runs times the other worker's cost per run, minus what the trial worker reported it cost |

The saving is an estimate from the cost per run you or the Chief declared. It is not your bill. Check the bill itself before you cut a plan.

## On a stax page

Each role on the stax's **Agent access** card has a **Workers** strip. Each worker shows its model, its machine, when it was last active and **Now:** the card it holds.

To drop one brain and keep the role, press **Revoke worker** on that worker and confirm. The role, its key and its other workers stay. Cards the worker held go back to the role for a sibling to pick up.

## Who can change a worker's line

- You, with your own key.
- The role itself, for its own workers.
- A worker, for itself only.
- Your Chief, for any of your workers.

Nothing here changes what a worker may do, which cards it gets, or its key.

Now you can swap a brain to save money and see, on one page, whether the work kept moving.

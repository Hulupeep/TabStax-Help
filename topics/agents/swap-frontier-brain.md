---
title: Swap Claude for Codex in one setting
parent: AI Integrations (MCP)
nav_order: 22
---

# Swap Claude for Codex in one setting {% include badge-partial.html %}

Your build listeners run their hard cards on Claude Code or Codex. One small file decides which, with no restart. One more command moves every Claude builder to a new model.

## Why it matters to you

Tuesday, 15:12. Claude has used three quarters of its week, and your OpenAI plan has room to spare. Reinstalling 21 listeners to switch is an afternoon gone.

The brain is a part you can change. Your roles, briefs and cards stay where they are.

## How to do it

1. Sign Codex in to the account you want it to use.
2. On the worker machine, run `heystax fleet runner set codex`. It writes `~/.config/heystax/frontier.json` and keeps a backup. Add `codex_home` to the file to point at a separate Codex sign-in.
3. The next build run uses `codex exec` with the same prompt and the same access.
4. To go back, run `heystax fleet runner set claude`.
5. To force one choice for a session, set `HEYSTAX_FRONTIER=codex` or `claude`.

## What never swaps

- Runs in a plain folder with no git worktree of their own, such as content roles.
- Runs held to edit-only autonomy. Only Claude can be held there.
- Roles with a custom prompt, and listeners that already run Kimi or Codex.

Run `heystax update` before you switch.

## When a cheap brain runs dry

A routine on a cheap brain can find its quota spent. With CLI 0.22.0, it tries once more on the brain your `frontier.json` names.

- One retry per run, never a loop. The receipt names both brains.
- The retry gets HeyStax only, with the routine's own access. Delete, go-ahead, key and send tools are off.
- To let a Claude retry read GitHub too, set `HEYSTAX_ROUTINE_READ_TOOLS=1`. It can then read pull requests, issues, runs and git history. Every write stays refused. This is in the repo CLI, not on npm.
- A routine that needs a tool the backup brain lacks waits out a quota hold instead. Its receipt says deferred, and no alert card comes until 24 hours after the hold ends. Repo CLI only.
- An expired Claude sign-in counts as spent too. The receipt shows the real error, not a bare exit code.
- At most 12 retries a day per machine. Set `HEYSTAX_ROUTINE_FALLBACK=off` to turn it off.
- A routine whose job lives in a machine unit is not improvised. Its receipt says so and gives the repair, `heystax routine doctor --fix --install`.

{% capture s %}
{% include anim/node.html x=80 y=40 label="Routine" sub="cheap brain" kind="agent" w=130 d=0.2 %}
{% include anim/edge.html x1=145 y1=40 x2=245 y2=40 kind="write" d=0.6 %}
{% include anim/node.html x=320 y=40 label="Quota spent" kind="note" w=140 d=1.0 %}
{% include anim/edge.html x1=320 y1=60 x2=320 y2=110 kind="dispatch" d=1.4 %}
{% include anim/node.html x=320 y=136 label="frontier.json" sub="Claude or Codex" kind="record" w=150 d=1.8 %}
{% include anim/edge.html x1=245 y1=136 x2=145 y2=136 kind="write" d=2.2 %}
{% include anim/node.html x=80 y=136 label="One receipt" sub="both brains named" kind="action" w=140 d=2.6 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 420 180" label="A routine whose cheap brain is out of quota runs once more on the brain frontier.json names, and leaves one receipt" caption="The routine starts on a cheap brain. Its quota is spent. It runs once more on the brain your frontier.json names, Claude or Codex, and leaves one receipt that names both." svg=s %}

## Move every builder to a new model

Sunday evening. All 20 Claude builders should move to a new model. With CLI 0.25.0, that is one command.

1. Run `heystax fleet status`. It lists each listener's role, brain, model, and whether it is mid-card.
2. Run `heystax fleet model set claude-opus-5-5 --dry-run` to see what would change. Then run it without `--dry-run`.
3. HeyStax tests the model with one short call first, and stops if it does not answer.
4. It switches one listener at a time. A listener mid-card is never restarted. It waits up to 30 minutes, and is named at the end if it is still busy.
5. A listener that is not back within 5 minutes returns to its old model and is flagged.
6. To undo, run `heystax fleet model rollback <tag>`.

Only builders switch. Your Chief, reviewers, Codex and Kimi listeners are listed with the reason and left alone. Add `--also <role>` for another role that builds in its own worktree.

Now you can move your hard work to whichever plan has room, or every builder to a new model, in one step.

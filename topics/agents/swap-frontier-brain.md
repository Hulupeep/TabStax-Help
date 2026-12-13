---
title: Swap Claude for Codex in one setting
parent: AI Integrations (MCP)
nav_order: 22
---

# Swap Claude for Codex in one setting {% include badge-partial.html %}

Your build listeners can run their hard cards on Claude Code or on Codex. One small file decides which. The next run follows it, with no restart.

## Why it matters to you

Tuesday, 15:12. Claude has used three quarters of its week, and your OpenAI plan has room to spare. Reinstalling 21 listeners to switch is an afternoon gone.

The brain is a part you can change. Your roles, briefs and cards stay where they are.

## How to do it

1. Sign Codex in to the account you want it to use.
2. On the worker machine, write `~/.config/heystax/frontier.json` with `{"runner":"codex"}`. Add `codex_home` to point at a separate Codex sign-in.
3. The next build run uses `codex exec` with the same prompt and the same access.
4. To go back, set `{"runner":"claude"}` or delete the file.
5. To force one choice for a session, set `HEYSTAX_FRONTIER=codex` or `claude`.

## What never swaps

- Runs in a plain folder with no git worktree of their own, such as content roles.
- Runs held to edit-only autonomy. Only Claude can be held there.
- Roles with a custom prompt, and listeners that already run Kimi or Codex.

The first live swap on 8 December caught two content roles by mistake. CLI 0.12.1 limits the swap to build runs with their own worktree. Run `heystax update` before you switch.

## When a cheap brain runs dry

A routine on a cheap brain can find its quota spent. With CLI 0.22.0, that run tries once more on the brain your `frontier.json` names, with the time left.

- One retry per run, never a loop. The receipt names both brains.
- The retry gets HeyStax only, with the routine's own access. Delete, go-ahead, key and send tools are off.
- At most 12 retries a day per machine. Set `HEYSTAX_ROUTINE_FALLBACK=off` to turn it off.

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

Now you can move your hard work to whichever plan has room, and a dry quota no longer loses the night's run.

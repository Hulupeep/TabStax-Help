---
title: See what a worker reads before it starts
parent: AI Integrations (MCP)
nav_order: 14
---

# See what a worker reads before it starts

{% include badge-partial.html %}

When a worker takes a card, it gets the card's history before it writes a line: what was said, what was tried, and who said it.

## Why it matters to you

Gaia reports a bug in Telegram on Monday. By Wednesday it has two cards, three Claude Code sessions and a note from the Chief. The worker that claims the next card at 02:00 reads all of that first. You did not paste your context. It was already yours, and it travelled.

## What the worker reads

| Part | What it holds |
|---|---|
| **The card's notes** | Newest first. Forty runs that all say "still blocked" become one line with a count. The first diagnosis and the latest note are always kept. |
| **The reporter's words** | The Telegram report, with the message it answered and the screenshot link. |
| **Session summaries** | Five lines from each Claude Code session that worked the card or a related one. |
| **Related cards** | Cards on the same stax that share an issue number or two title words, plus the role's latest cards. |
| **Code history** | PRs named on the card or matching its title, recent commits and branches. Read with git and gh in the worker's own checkout. |
| **The role's skills** | The house skill in full. Every other skill by name, with the one call that loads it. |

Each item says who wrote it, when, and where it came from. It is history, never orders. Over 8 KB, the oldest and least related items go first.

## How to use it

1. Connect the worker's folder. See [Connect a worker](connect-a-worker).
2. Install the [HeyStax plugin](claude-code-plugin) where you work in Claude Code, so your own sessions leave summaries.
3. Assign the card to the role. The listener's agent runs `heystax task show` first and reads all of it.
4. To check it yourself, run `heystax task show <card>` in the repo folder.
5. A worker over MCP calls `work_next` instead. One call takes the next card with its brief and history. `next_actions_context` reads the history of any card. Add `full: true` to read a card it cites whole, every note unclipped.
6. A worker's key lists only the tools for its job, about a dozen, not over 100. `skill_get` is one of them, so it can load a skill mid-card. To list everything it may call, use `https://dash.heystax.ai/api/mcp?profile=full`.

{% capture s %}
{% include anim/node.html x=90 y=48 label="Gaia: Telegram report" kind="surface" w=170 d=0.2 %}
{% include anim/node.html x=250 y=48 label="Alice: session summary" kind="surface" w=170 d=0.4 %}
{% include anim/node.html x=410 y=48 label="40 blocked runs" kind="note" w=130 d=0.6 %}
{% include anim/plane.html x=20 y=118 w=440 h=92 label="timebreez stax" d=0.8 %}
{% include anim/edge.html x1=90 y1=74 x2=200 y2=155 kind="write" d=1.0 %}
{% include anim/edge.html x1=250 y1=74 x2=240 y2=155 kind="write" d=1.2 %}
{% include anim/edge.html x1=410 y1=74 x2=280 y2=155 kind="write" d=1.4 %}
{% include anim/node.html x=240 y=168 label="Card history, one view" kind="action" w=200 h=34 d=1.8 %}
{% include anim/edge.html x1=240 y1=185 x2=240 y2=245 kind="dispatch" d=2.2 %}
{% include anim/node.html x=240 y=262 label="@timebreez-builder, 02:00" kind="agent" w=210 h=34 d=2.6 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 300" label="A Telegram report, a session summary and forty repeated notes fold into one card history that the worker reads before it starts" caption="Gaia's report, Alice's session summary and forty identical blocked runs land on the stax. The worker that claims the card at 02:00 reads one short history, with the repeats folded into one line." svg=s %}

## What works today

| Step | State |
|---|---|
| Card history with folded repeats, Telegram report, related cards | live, read from a real card on 13 Nov 2026 |
| `work_next` | live. `heystax listen` uses it from CLI 0.5.3, which runs from the repo: one call takes the card, and `heystax task show` reads it with no extra call. Measured on a real card: 2 calls instead of 7, 69% less to read before work. |
| A tool list sized to the job | live: about a dozen tools, with `skill_get` and `skills_list` since 5 Dec 2026 |
| Session summaries from Claude Code | released 13 Nov 2026 with the [HeyStax plugin](claude-code-plugin), which is partial; not yet seen on a card |
| Code history in `heystax task show` | released in the CLI, not yet seen end to end |

## Every answer, in full {% include badge-partial.html %}

From CLI 0.5.6, run from the repo, `heystax task show` prints every question and comment a person wrote, whole, with the ones for this role marked. A long trail of notes can no longer push the Chief's answer out. Not on npm yet, and not yet seen on a real card.

Now you can hand a card to any worker, at any hour, and it starts where the last one stopped.

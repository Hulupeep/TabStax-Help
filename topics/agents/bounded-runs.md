---
title: Keep worker runs small
parent: AI Integrations (MCP)
nav_order: 21
---

# Keep worker runs small {% include badge-partial.html %}

A worker run now has a size limit. When it hits the limit it stops, keeps its work on a branch and hands the card back. Everything here is in the repo CLI, not on npm yet.

## Why it matters to you

Tuesday, 8 December. One listener had read the same PDFs 18 times, 2.4 million characters a read.

You pay for every token a worker re-reads. Small runs leave quota for the work that needs it.

## When a run stops

| Card size | The run stops at |
|---|---|
| Small | 300,000 tokens |
| Medium, or no size set | 800,000 tokens |
| Hard | 2 million tokens |

A token read from cache counts as a tenth. The size is the `needs` size on the card.

{% capture s %}
{% include anim/node.html x=75 y=50 label="Card" sub="size: medium" kind="action" w=120 d=0.2 %}
{% include anim/edge.html x1=135 y1=50 x2=170 y2=50 kind="dispatch" d=0.6 %}
{% include anim/node.html x=240 y=50 label="Worker run" sub="counts its tokens" kind="agent" w=140 d=0.9 %}
{% include anim/edge.html x1=310 y1=50 x2=345 y2=50 kind="write" d=1.3 %}
{% include anim/node.html x=405 y=50 label="Finished" sub="opens the PR" kind="record" w=120 d=1.6 %}
{% include anim/edge.html x1=240 y1=76 x2=240 y2=124 kind="write" d=2.0 %}
{% include anim/node.html x=240 y=150 label="Stopped at 800,000" sub="work on a branch, no PR" kind="note" w=200 d=2.3 %}
{% include anim/edge.html x1=140 y1=150 x2=75 y2=76 cx=75 cy=150 kind="dispatch" d=2.8 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 190" label="A medium card starts a worker run; the run finishes and opens a pull request, or stops at 800,000 tokens and hands the card back with its work on a branch" caption="A medium card starts a run. If it finishes, it opens a pull request. If it reaches 800,000 tokens first, it stops. Its work stays on a branch with no pull request, and the card goes back with a note." svg=s %}

The note on the card says how many tokens the run used and names the branch, so the next worker starts from there. A runner that reports its tokens only at the end cannot be stopped midway.

## What else keeps runs small

| Limit | What it does for you | CLI |
|---|---|---|
| **Read guard** | A Claude run that tries to read a file over 200 KB whole is told to read a slice, search, and summarise once. | 0.10.1 |
| **`heystax llm card`** | A cheap per-card runner with a bounded context. It never calls delete, revoke, key or billing tools. | 0.11.0 |
| **`heystax llm init`, `check`, `run`** | One model setting with failover: OpenRouter, then a provider direct, then a local Ollama model. The setting file holds no keys. | 0.9.0 |
| **Budget alarm** | A routine over 1 million input tokens finishes, but its receipt starts `OVER BUDGET:` and one card goes to its role. | 0.19.0 |
| **Daily cap** | A routine with `limits.max_runs_per_day` runs at most that many times a day on one machine. Later fires leave a receipt that says skipped. | latest |

## How to do it

1. On your worker machine, run `heystax update`, then restart your listeners.
2. To change a stop, set `HEYSTAX_RUN_STOP_TOKENS_SMALL`, `_MEDIUM`, `_HARD` or `_DEFAULT` (cards with no size) on the listener.
3. To cap a routine, set `limits.max_runs_per_day`. To change its alarm, set `limits.max_input_tokens` or `limits.max_cost_usd`.
4. For an OpenAI-compatible worker, run `heystax llm init`, then `heystax llm check --smoke`, then wrap its runner: `heystax llm run -- <your runner>`.
5. To keep a listener to one stax, use `--only-stax`. Without it, it takes its role's cards on every stax the role is on.

Now you can run more cards on the same quota, and a run that goes wild stops itself.

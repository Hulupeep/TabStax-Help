---
title: Keep worker runs small
parent: AI Integrations (MCP)
nav_order: 21
---

# Keep worker runs small {% include badge-partial.html %}

Five changes keep a worker's run short and its bill small. Each one is in the repo CLI, not on npm yet. Run `heystax update` on the machine where your listeners live.

## Why it matters to you

Tuesday, 8 December. Claude's weekly quota was at 76%. One listener had read the same PDFs 18 times, 2.4 million characters a read.

You pay for every token a worker re-reads. Small runs leave quota for the work that needs it.

## What changed

| Change | What it does for you | CLI |
|---|---|---|
| **Read guard** | A Claude listener run that tries to read a file over 200 KB whole is told to read a slice, search, and summarise once. | 0.10.1 |
| **`heystax llm card`** | A cheap per-card runner with a bounded context. It uses the listener's allowed tools only, and never calls delete, revoke, key or billing tools. | 0.11.0 |
| **`heystax llm init`, `check`, `run`** | One model setting with failover: OpenRouter, then a provider direct, then a local Ollama model. When all are down, the card goes to another worker. The setting file holds no keys. | 0.9.0 |
| **Every stax** | A listener takes its role's cards on every stax the role is on. Use `--only-stax` to keep to one. | 0.9.2 |
| **Budget alarm** | A routine run over 1 million input tokens keeps its real outcome, but its receipt starts `OVER BUDGET:` and one card goes to the routine's role. The job is never stopped. | 0.19.0 |

A card the cheap worker escalates never bounces back down and up again.

## How to do it

1. On your worker machine, run `heystax update`, then restart your listeners.
2. For an OpenAI-compatible worker, run `heystax llm init`, then `heystax llm check --smoke`.
3. Wrap its runner: `heystax llm run -- <your runner>`.
4. To change a routine's budget, set `limits.max_input_tokens` or `limits.max_cost_usd` on the routine.

A firm size limit on each per-card run is still being finished. Until then, watch the cost per card in your run reports.

Now you can run more cards on the same quota, and a token spike reaches you as a card, not a surprise.

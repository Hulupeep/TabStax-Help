---
title: Keep worker runs small
parent: AI Integrations (MCP)
nav_order: 21
---

# Keep worker runs small {% include badge-partial.html %}

Four changes keep a worker's run short and its bill small. Each one is in the repo CLI. Run `heystax update` on the machine where your listeners live.

## Why it matters to you

Tuesday, 8 December. Claude's weekly quota was at 76%. One listener had read the same downloaded PDFs 18 times, 2.4 million characters a read, and carried every read into every later turn.

You pay for each token a worker re-reads. Small runs leave quota for the work that needs it.

## What changed

| Change | What it does for you | CLI |
|---|---|---|
| **Read guard** | A Claude listener run that tries to read a file over 200 KB whole is told to read a slice, search, and summarise once. Slash-command listings are off too. | 0.10.1 |
| **`heystax llm card`** | A cheap per-card runner with a bounded context. It uses the listener's allowed tools only, and never calls delete, revoke, key or billing tools. | 0.11.0 |
| **`heystax llm init`, `check`, `run`** | One model setting with failover: OpenRouter, then a provider direct, then a local Ollama model. When all are down the card goes to another worker, and it does not count as a failed try. The setting file holds no keys. | 0.9.0 |
| **Every stax** | A listener takes its role's cards on every stax the role is on. Before, it only watched one, and cards elsewhere waited for nobody. Use `--only-stax` to keep the old way. | 0.9.2 |

The cheap worker's own triage now escalates a card only once. A card it sends up never bounces back down and up again.

## How to do it

1. On your worker machine, run `heystax update`.
2. Restart your listeners so they pick up the new version.
3. For an OpenAI-compatible worker, run `heystax llm init`, then `heystax llm check --smoke`.
4. Wrap its runner: `heystax llm run -- <your runner>`.

Keeping each per-card run under a firm size limit is still being finished. Until then, watch the cost per card in your run reports.

Now you can run more cards on the same quota, and your cheap worker reaches every stax its role is on.

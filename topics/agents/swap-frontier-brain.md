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
2. On the worker machine, write `~/.config/heystax/frontier.json` with `{"runner":"codex"}`. You can add `codex_home` to point at a separate Codex sign-in.
3. The next build run uses `codex exec` with the same prompt and the same access.
4. To go back, set `{"runner":"claude"}` or delete the file.
5. To force one choice for a session, set `HEYSTAX_FRONTIER=codex` or `claude`.

## What never swaps

- Runs in a plain folder with no git worktree of their own, such as content roles. They stay on Claude.
- Runs held to edit-only autonomy. Only Claude can be held there.
- Roles with a custom prompt, and listeners that already run Kimi or Codex.

The first live swap on 8 December caught two content roles by mistake. CLI 0.12.1 limits the swap to build runs with their own worktree. Run `heystax update` before you switch.

Now you can move your hard work to whichever plan has room, today, and back again tomorrow.

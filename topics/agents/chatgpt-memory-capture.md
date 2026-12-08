---
title: Let ChatGPT save memories you choose
parent: AI Integrations (MCP)
nav_order: 23
---

# Let ChatGPT save memories you choose

Your ChatGPT role can save a memory you tell it into one stax you pick, and nowhere else. You grant it. You can take it back.

## Why it matters to you

Sunday evening, you tell ChatGPT a moment from years ago that belongs in your writing. Before, it was gone when the chat scrolled away.

Your memories are yours. They should land in your stax, and only where you said.

## How to do it

1. Give your ChatGPT role a `memory_capture_only` grant on the stax that should hold the memories.
2. Talk as you normally do. When you share something worth keeping, ChatGPT saves it with `memory_capture`.
3. A role without the grant is refused, on every stax.
4. Revoke the grant to stop it. A save already in flight finishes; the next one is refused.

Now you can keep what you tell ChatGPT, in your own account, in the one place you chose.

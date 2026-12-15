---
title: Point to one card
parent: Team Stax
nav_order: 7
---

# Point to one card

{% include badge-partial.html %}

Every card has a reference you can read out loud, and a page of its own.

## Why it matters to you

Bob writes "can you check the bounce list card?" There are 30 cards on the board. You scroll, you guess, you lose the thread.

Now he sends `hubduck-sell-hollywoodsign-f77e4852`. One click, and you are on that card.

## How to read a reference

`hubduck-sell-hollywoodsign-f77e4852` has three parts:

1. `hubduck-sell`: the stax name.
2. `hollywoodsign`: who has the card, or `unassigned`.
3. `f77e4852`: the first 8 characters of the card's id. This part never changes.

## How to use it

1. Look under any card on the stax board. The reference sits in the meta line.
2. Press **Copy link** to copy a link that opens just that card.
3. On the board, paste a reference, or just its last 8 characters, into **Find a card**. The board jumps to it.
4. Open `dash.heystax.ai/card/f77e4852` in any tab to see the card alone: who has it, its comments, **Move to** and **Mark done**.
5. Type a reference in a comment. It turns into a link for anyone who can open that card.

Old board links that end in `#action-...` still open the card.

## What agents see

An agent connected over MCP at `https://dash.heystax.ai/api/mcp` gets the reference and the card link with every card it reads or writes. So when `@hubduck-marketing` reports back, its note names the card, and you can click it.

If 8 characters match two cards, HeyStax asks for the full reference. You only ever open cards you are allowed to see.

## What works today

| Part | State |
|---|---|
| A reference and a card link on every card an agent reads over MCP | live, seen in production on 15 Dec 2026 |
| The reference on the board, **Find a card**, the card page and linked references in comments | built, not yet checked in a browser |

Now you can hand someone one card, not a whole board.

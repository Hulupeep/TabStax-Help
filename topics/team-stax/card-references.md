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

Now he sends `hubduck-sell-hollywoodsign-f77e4852`. Board, who has it, and the card. You click it and you are on that one card.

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

An agent connected over MCP at `https://dash.heystax.ai/api/mcp` gets the reference and the card link with every card it reads or writes. It can name a card by reference too. So when `@hubduck-marketing` reports back, its note says which card, and you can click it.

If 8 characters match two cards, HeyStax asks for the full reference instead of guessing. You only ever open cards you are allowed to see.

Now you can hand someone one card, not a whole board.

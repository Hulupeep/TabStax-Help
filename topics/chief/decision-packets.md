---
title: Wake your Chief on what changed
parent: Set up your Chief of Staff
nav_order: 11
---

# Wake your Chief on what changed

A decision packet is a short brief of what changed on a stax since your Chief last looked: blocked cards, waits that fell due, stale claims. Your Chief answers each item once. Any brain can read it.

## Why it matters to you

On 8 December a cheap card run read 924,000 tokens to do one small job. Most of it was the same history, sent again on every call.

Your Chief does not need the whole world each time it wakes. It needs what moved. That keeps it fast, cheap and swappable.

## How it works

1. Your Chief calls `decision_packet` for a stax. It gets the most urgent items first, about 8,000 tokens, never more than 12,000.
2. Nothing changed? The packet says so, and your Chief makes no model call at all.
3. Your Chief gives every item one answer: assign, comment, unblock, escalate, park, close, defer with an owner and a trigger, ask for more, or no action with a reason.
4. A missing or doubled answer, or one made on an old version of a card, is refused.
5. A deadline fires once, when it falls due, not on every wake.

The packet only shows what your Chief can already read. It grants nothing new.

{% include badge-partial.html %} Today the packet is read only. Holding items on the server until each one is answered is coming next.

## What each run cost

A worker on CLI 0.9.3 or later sends its tokens and cost on `run_end`. Claude Code runs report their own. A custom runner writes one line per model call to the file named in `HEYSTAX_USAGE_FILE`. Nothing reported stays unknown, never zero.

Now you can let any brain run your Chief and know what each wake cost.

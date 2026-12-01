---
title: Pay contractors on time
parent: Surfaces
nav_order: 6
---

# Pay contractors on time

Your 08:00 receipt opens with **You owe** when someone who logs hours for you is waiting on money.

## Why it matters to you

Gaia submits her week on Friday. You are deep in a launch. Three weeks later she has to ask you to pay her, and you both feel it.

Nobody should have to chase you for money they earned. A submitted timesheet now shows up in your morning, every morning, until it is settled.

## What it shows

One line per thing that waits on you, oldest first, at most five:

- **Hours submitted, no invoice yet.** Weeks your contractor sent that no invoice covers.
- **Invoice waits for your approval.**
- **Invoice approved, not marked paid.**

Each line says how many days it has waited, and adds *(late)* from 7 days and *(overdue)* from 14. Each has a link straight to the page where you act.

```
You owe
1. Gayathrri S: invoice USD 725.20 approved, not marked paid, 81 days waiting (overdue). Pay, then mark paid: https://dash.heystax.ai/billing/invoice/…
2. Gayathrri S: 4 weeks of hours submitted, no invoice yet, 25 days waiting (overdue). Make the invoice: https://dash.heystax.ai/billing/…
Paid already? Reply to this message with: paid <number> <bank reference>
```

## How to clear a line

1. Tap the link in the line.
2. Make the invoice, approve it, or pay it from your bank.
3. Mark it paid with the transfer reference.
4. Next morning the line is gone.

Already paid outside HeyStax? Mark it paid anyway. That is what stops the line.

## Or open Billing

Open [dash.heystax.ai/billing](https://dash.heystax.ai/billing). The top box, **Waiting on you**, counts what to approve, what to pay and what to invoice. One button takes you to the oldest one.

On the invoice, Approve or Mark paid sits at the top. You see the amount before you scroll.

## Mark it paid without opening the web

You paid Gaia from your bank on the train. Now tell HeyStax in the same breath.

- **In Telegram:** reply to the receipt with `paid 2 Wise 2 Dec`. The number is the line; the rest is your bank reference.
- **In any chat on your own key** (Grok, Claude, ChatGPT): "Mark Gaia's September invoice paid, ref Wise 2 Dec." It shows you what it will do, then does it when you say yes.

For hours with no invoice yet, the same reply makes the invoice from those weeks, approves it and marks it paid in one go. The reference is stored on the invoice, and you can see who marked it and when.

A role or bot on its own key can never mark anything paid. It is your money, so it is your key.

## Who sees it

- You, in the 08:00 Telegram message, `/receipt` and the top of HQ.
- Your Chief, through `receipt_get`, but only for stax you let it manage. Its pay-watch routine keeps one "Pay contractors" card for overdue items. It never pays, approves or marks anything paid. Money stays your move.
- Only engagements where you pay someone else, and only while they are still logging time (a timesheet in the last 60 days).

Now you can stop being the reason someone waits for their pay.

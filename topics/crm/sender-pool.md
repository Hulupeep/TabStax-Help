---
title: Send from a pool of warmed mailboxes
parent: Run outreach with the CRM
nav_order: 8
---

# Send from a pool of warmed mailboxes

{% include badge-planned.html %}

Your outreach will go out from several warmed mailboxes on separate sending domains. HeyStax will pick which one sends next. You won't have to touch any of it.

## Why it matters to you

Bob runs cold email for a schools product from his own work inbox. He keeps it under 30 a day, because one spam flag would hit his real mail too. He has 6,000 schools researched and sends 18 a day. The list won't run out. The sending will never catch up.

The fix is more mailboxes, not a harder-pushed one. Each new mailbox has to warm up slowly, though. A bounce spike should stop it before it burns the domain, and a domain missing SPF, DKIM or DMARC shouldn't send at all. Juggling that by hand across six inboxes is exactly the work you were trying to get rid of.

## How it will work

1. **Buy a sending domain or two**, such as `gethubduck.com`, separate from your main domain. Add two or three mailboxes on each.
2. **Register each mailbox** with `crm_sending_account_set`. It joins the stax's pool and starts its warm-up ramp.
3. **Check the domain** with `crm_sending_account_check`. HeyStax looks up SPF, DKIM and DMARC itself.
4. **Reserve with `sending_account: "auto"`.** HeyStax picks the mailbox with the most room and tells the bot which one to use.
5. **Watch the pool** with `crm_send_query` view `accounts`: each mailbox's phase, cap, room left, domain state and bounce rate.

## The rules HeyStax will enforce

| Rule | What happens |
|---|---|
| Warm-up ramp | 0 cold sends for 14 days (the warm-up tool sends instead), then 10, 20 and 35 a day. Caps rise on their own. |
| Bounce brake | 2 or more bounces and over 3% in 7 days pause the mailbox (`ACCOUNT_PAUSED`). One card opens to fix it. Resuming takes a note. |
| DNS gate | No passing SPF, DKIM and DMARC check in the last 8 days means the mailbox is refused (`DOMAIN_NOT_READY`). |
| Your call only | Skipping or shortening a mailbox's ramp needs your own token. |

Mailboxes you haven't registered keep working exactly as they do today.

**Coming next:** this is built and tested ([tabstax#1462](https://github.com/Hulupeep/tabstax/issues/1462)). It goes live once the production database change is applied.

Now you can grow reach by adding mailboxes, and let the bots run them without burning your own domain.

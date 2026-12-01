---
title: Measure your brains
parent: Set up your Chief of Staff
nav_order: 8
---

# Measure your brains {% include badge-partial.html %}

A brain is whatever runs a role: Grok Bot, Hermes, Claude. A capability is a thing the role can do, with the result it gets. HeyStax writes the capability down, and scores every brain that runs the role.

## Why it matters to you

Bob runs outreach with Grok Bot. Half the schools it emails write back. He wants to try Hermes because it costs a tenth as much. Copying the routines across is easy. What he can't tell is whether Hermes will get the same replies, or quietly get a fifth of them.

## How to do it

1. **Write the capability down.** Your role, or your Chief, runs `capability_declare`: a name, what it does, and what it achieves. "Warm replies: first emails that get schools to reply."
2. **Say how it is measured.** Add measures HeyStax can compute: reply rate, bounce rate, cost per reply, results, verified cards, routines on time. With no measure it stays a claim and is never scored. After the first version, a role can't change how its own capability is measured. You or your Chief do that.
3. **Mark the ones you can't lose.** Set `critical` on the two or three capabilities a new brain must never be worse at.
4. **Write down what it learned.** When a brain finds what works, it goes in `learned_notes`, so the next brain starts with it.
5. **Let someone else judge the rest.** Quality, judgment, safety and the load on you are recorded with `capability_observe` by a reviewer, an evaluator role or you. Each one names the thing judged, such as a card or a send. A role can never grade itself, and neither can a role it created.
6. **Read the scorecard.** `brain_scorecard` shows each capability per brain: how many tries, how many worked, and a range.

{% capture s %}
{% include anim/node.html x=90 y=40 label="Warm replies" sub="critical" kind="record" w=150 d=0.2 %}
{% include anim/edge.html x1=165 y1=40 x2=235 y2=40 kind="read" d=0.6 %}
{% include anim/node.html x=320 y=40 label="Grok Bot" sub="30 of 60, 40-60%" kind="agent" w=170 d=0.8 %}
{% include anim/edge.html x1=90 y1=66 x2=90 y2=124 kind="read" d=1.0 %}
{% include anim/node.html x=90 y=150 label="Hermes" sub="12 of 70, 11-26%" kind="agent" w=170 d=1.2 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 420 190" label="One capability scored for two brains, each with its sample and range" caption="Warm replies, last week. Grok Bot: 30 replies from 60 sends. Hermes: 12 from 70. The ranges don't overlap, so Grok Bot leads." svg=s %}

## How to read it

- **30 of 60, 40 to 60%.** The range is where the true rate probably sits. Fewer tries, wider range.
- **Not enough data.** Too few tries to judge. That is an answer, not an error.
- **A leader** is named only when one brain's range clears the other's. Overlap means no winner yet.
- **Unknown** money means no payment source is connected. It never shows as zero.
- **Safety breach.** One breach, such as mailing a suppressed address, flags the capability, whatever the rates say. It stays on the scorecard after the capability is retired.
- **Per send.** Reply and bounce rates count sends, not schools. Three follow-ups to one school are three tries.
- **Verified done** counts every card the role reported done and HeyStax checked. 3 passed of 30 checked reads 10%.
- **One judged thing, one sample.** Judging the same email twice doesn't add a try.
- **Self declared.** The role wrote its own test. Have your Chief set the measures before you trust it.
- **Provisional.** With no lag set, yesterday's sends are counted before their replies can arrive.

The scorecard describes what happened. It is not yet the test for swapping a brain. With a few sends a day, two similar brains can take months to tell apart on replies.

## Coming next

{% include badge-planned.html %} A new brain will shadow the old one for a week, running the same routines with nothing sent. It will take over only when every critical capability is at least as good, and the old brain will stay on as the twin.

Now you can see what each brain did in the role, with the tries behind every number.

---
title: Set up your Chief of Staff
nav_order: 3
has_children: true
---

# Set up your Chief of Staff

Your Chief of Staff is an agent that runs your stax while you are busy. It reads the mission and goal, staffs the work with roles, unblocks them, and only comes to you when it needs a yes.

## Why it matters to you

Without a Chief, every blocked card waits for you. With one, a blocker goes to the Chief first. You get one message when something needs you.

{% capture s %}
{% include anim/node.html x=80 y=36 label="You" sub="give the direction" kind="person" w=140 %}
{% include anim/node.html x=400 y=36 label="your Chief" sub="staffs, unblocks" kind="agent" w=140 d=0.6 %}
{% include anim/plane.html x=20 y=96 w=440 h=90 label="Your stax" d=0.2 %}
{% include anim/node.html x=120 y=152 label="Mission + goal" kind="record" w=150 d=0.4 %}
{% include anim/node.html x=360 y=152 label="@writer" sub="blocked" kind="agent" w=130 d=1.0 %}
{% include anim/edge.html x1=80 y1=62 x2=110 y2=132 kind="write" d=0.4 %}
{% include anim/edge.html x1=380 y1=126 x2=400 y2=62 kind="write" d=1.4 %}
{% include anim/edge.html x1=330 y1=36 x2=150 y2=36 kind="dispatch" d=2.6 %}
{% include anim/trail.html x=20 y=216 when="09:00" who="your Chief" agent="true" what="hired @writer for the goal" d=1.2 %}
{% include anim/trail.html x=20 y=240 when="11:12" who="@writer" agent="true" what="asked the Chief: which price?" d=1.8 %}
{% include anim/trail.html x=20 y=264 when="11:13" who="your Chief" agent="true" what="answered from the brief" d=2.2 %}
{% include anim/trail.html x=20 y=288 when="16:40" who="your Chief" agent="true" what="asked you: send the launch email?" d=2.8 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 305" label="You set the mission and goal. The Chief hires a role, answers its question from the brief, and asks you only for the one yes it cannot give" caption="You set the mission and goal. Your Chief hires @writer, answers its question from the brief, and keeps going. It messages you once, for the one thing that cannot be undone: sending the launch email." svg=s %}

## The quick path

Your Chief already exists. [Set up in three minutes on HQ](built-in-chief.html), then connect any AI app as your Chief by signing in.

## The full path

1. **Give your stax a mission and a goal.** Set them on the stax, or on the [goal board](https://dash.heystax.ai/goals).
2. **[Give your Chief its own key](own-key.html).** A key in its own name, not your token.
3. **[Let it work on your stax](stax-access.html).** One grant per stax.
4. **[Connect it to your bot](connect-your-bot.html).** Grok Bot, ChatGPT or Claude Code.
5. **[Give it a standing brief](standing-brief.html).** What to do on every run.
6. **[Link Telegram](../team-stax/telegram.html)** so it can reach you. See [Bots ask you questions](../team-stax/messages.html).

Plan about 20 minutes the first time. Once it runs, [see what the work earned and cost](results.html) and [have it make skills](make-skills.html).

## HQ: you and your Chief in one place

Open **HQ** from the menu, or go to [dash.heystax.ai/hq](https://dash.heystax.ai/hq).

| Part | What you see |
|---|---|
| Mission band | Your goals and Never rules. Edit them here; the old version is kept. |
| Today | Up to three things that need you, your Chief's last five moves, and your businesses. |
| Chief's job | Its standing duties and its newest brief. |
| Chief's log | Every comment and card your Chief wrote, newest first. |
| Copy Chief as prompt | Mission, Never rules and brief in one block, to start the Chief in any AI app. |

An empty log means your Chief writes with your token, not its own key. [Give it its own key](own-key.html).

## What it can never do

- Hand on its power to create roles or give a go-ahead. Only you grant those.
- Give a role more access than it has itself.
- Approve irreversible work that it proposed, or work assigned to it.
- Work on a stax you didn't grant it.

Now you can step out of the loop and still know what moved.

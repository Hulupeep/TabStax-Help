---
title: My offline agent
parent: Surfaces
nav_order: 7
---

# My offline agent

{% include badge-partial.html %}

My offline agent is HeyStax on paper and on disk. It needs no internet and no model, and it still tells you what to do next. Every morning at 06:00 you get a workbook PDF. Every hour your computer keeps a plain markdown copy of every stax.

## Why it matters to you

The internet drops. The models are down. The dash will not load. Your routine was built around one screen, and now it is gone.

For a brain that runs on routine, that is not a lost morning. It can be a lost month.

The kit keeps the shape of your day outside the system that broke. Your context is yours, so it should still be there when the system is not.

## How to do it

1. **Build the command once.** It is not on npm yet: in the HeyStax repo, `cd cli && npm i && npm run build && npm link`. Check `heystax --version` shows 0.7.2 or later.
2. **Save your key.** Run `heystax offline key` and paste your own HeyStax key (it starts `tabstax_`). It is saved for you only, and never printed.
3. **Make the first copy.** Run `heystax offline workbook`. It writes `~/HeyStax-offline`.
4. **Print the restart card.** It is `~/HeyStax-offline/pdf/restart-card.pdf`. Print it once. Keep it where you start your day.
5. **Turn it on.** Run `heystax offline install`. The copy refreshes every hour, and the workbook lands at 06:00, Dublin time.
6. **Send it somewhere you can reach.** In `~/.config/hey/offline.env`, set a Google Drive folder, an rclone remote or an email address. `heystax offline help` lists the lines.

{% capture s %}
{% include anim/node.html x=90 y=40 label="Your stax" sub="read every hour" kind="stax" w=150 %}
{% include anim/edge.html x1=165 y1=40 x2=245 y2=40 kind="dispatch" d=0.5 %}
{% include anim/node.html x=330 y=40 label="Your computer" sub="~/HeyStax-offline" kind="surface" w=170 d=0.8 %}
{% include anim/edge.html x1=300 y1=66 x2=110 y2=124 kind="write" d=1.4 %}
{% include anim/edge.html x1=330 y1=66 x2=260 y2=124 kind="write" d=1.6 %}
{% include anim/edge.html x1=360 y1=66 x2=405 y2=124 kind="write" d=1.8 %}
{% include anim/node.html x=95 y=150 label="Markdown" sub="Today.md, a page per stax" kind="record" w=170 d=2.2 %}
{% include anim/node.html x=260 y=150 label="Workbook PDF" sub="06:00, Drive, email" kind="record" w=150 d=2.4 %}
{% include anim/node.html x=405 y=150 label="Restart card" sub="printed once" kind="note" w=130 d=2.6 %}
{% include anim/trail.html x=20 y=214 when="06:00" who="your computer" agent="true" what="workbook made and sent" d=3.0 %}
{% include anim/trail.html x=20 y=238 when="09:10" who="you" what="internet down, open the PDF, pick 3" d=3.4 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 260" label="The offline kit: your computer reads your stax every hour and writes a markdown copy, a 06:00 workbook PDF and a restart card" caption="Your computer reads your stax every hour. It keeps a markdown copy, makes the workbook at 06:00 and sends it on. When the internet goes at 09:10, you open the PDF and pick 3." svg=s %}

## What is in the workbook

- **Page 1, today.** Your mission line. The stax you set for today, or your Must, Should and Good lanes. Three next actions each, with a box to tick. What needs you. Dates in the next 14 days.
- **A page per stax** you are focused on: mission, goals, next actions, who you are waiting on, dates, people.
- **The rest**, one line each, then a **log page** to write on, then the **restart card**.

## The restart card

One page for the morning the system goes quiet. Every step is something your hands do, in order. A next action starts with a verb you could watch someone do.

1. Open the notebook to a clean page. Write the date.
2. Write the title "Today's plan". Copy the mission line under it.
3. List 3 items, each starting with a verb: "Email Tom the mileage sheet." Not "taxes".
4. Draw a box in front of each. Set a timer for 50 minutes. Do item 1 only.
5. Write one log line per thing done, on paper or in `OutageLog.md`.

It also asks the five "where was I?" questions. If the routine is gone for weeks, do only the notebook, the title, 3 verbs and one timer, three days in a row. Then add one thing back.

## Good to know

- The kit only reads. Nothing you write in the markdown folder goes back to HeyStax.
- Write what you did during an outage in `OutageLog.md` in that folder. Refreshes never touch it. Type it in when HeyStax is back.
- A failed refresh never wipes the copy. `LAST-SYNC.md` says when the last good one was.
- If HeyStax cannot be reached at 06:00, the workbook is made from the last good copy, and its file name says so.

Now you can lose the internet, the models or the dash, and still know what to do next.

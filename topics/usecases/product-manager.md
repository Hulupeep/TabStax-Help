---
nav_exclude: true
---

# Priya moves a stream forward in a 15-minute gap

[← Back to Use Cases](index.md)

Priya is a product manager with three streams: a mobile redesign, an API platform and an analytics MVP. She has 15 minutes between two meetings.

Last week that gap went on 40 Slack messages, an old Figma link and a Jira comment. Nothing moved.

## The stax

One stax per stream.

| Stax | Mission | Goal | Next Action |
|---|---|---|---|
| **Mobile redesign** | Make checkout easy on a phone | Design handoff signed off by 28 Nov | Ask Sarah to confirm the handoff date |
| **API platform** | Let partners build without asking us | Spec v2 agreed with engineering | Follow up with Omar on the auth section |
| **Analytics MVP** | Show customers their own usage | First dashboard in front of three customers | Unblock the design review |

## What happens

1. **Save the tabs.** With the TabStax extension each stax keeps its own tabs: the PRD, the Figma file, the filtered Jira board, the Slack channel.
2. **Share each one.** Sarah and the designers are on Mobile redesign. Omar and the engineers are on API platform. They open the same tabs and next actions.
3. **Use the gap.** At 11:45 Priya opens Mobile redesign. Only those tabs, and one next action: ask Sarah.
4. **Hand it on.** She types `Confirm the handoff date @sarah`. It moves to Sarah's column.
5. **Ask without hunting.** Before the next meeting she asks Claude, connected to HeyStax, "what is open on API platform?" It answers from the stax.

{% capture s %}
{% include anim/node.html x=70 y=40 label="Priya" sub="11:45" kind="person" w=110 d=0.2 %}
{% include anim/edge.html x1=125 y1=40 x2=215 y2=40 kind="write" d=0.6 %}
{% include anim/node.html x=300 y=40 label="Mobile redesign" sub="one stax" kind="stax" w=160 d=1.0 %}
{% include anim/edge.html x1=300 y1=66 x2=300 y2=114 kind="dispatch" d=1.4 %}
{% include anim/node.html x=300 y=140 label="Sarah" sub="confirm handoff date" kind="person" w=170 d=1.8 %}
{% include anim/edge.html x1=230 y1=62 x2=110 y2=118 kind="read" d=2.2 %}
{% include anim/node.html x=70 y=140 label="Claude" sub="reads the stax" kind="agent" w=110 d=2.6 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 400 185" label="Priya writes one next action to the stax, it lands with Sarah, and Claude reads the same stax" caption="Priya writes one next action into Mobile redesign. It lands in Sarah's column. Claude reads the same stax when Priya asks what is open." svg=s %}

## After

The gap moved one stream. The other two wait in their stax, next action and all.

**It travels.** The same next actions show in Chrome, on the dashboard and in Claude.

## What works today

| Step | State |
|---|---|
| Save and reopen a stax's tabs with the TabStax extension; share the stax | live |
| Type `@handle` in a next action on a shared stax to assign it | live |
| Ask Claude or ChatGPT about the stax over MCP | live with your token; Claude.ai on the web is partial |

Now you can turn a 15-minute gap into progress, not a search.

[← Back to Use Cases](index.md)

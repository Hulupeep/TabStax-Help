---
title: Connect a bot by sign-in
parent: AI Integrations (MCP)
nav_order: 8
---

# Connect a bot by sign-in

Add HeyStax as a connector in your AI app, sign in, and pick the role the bot works as. You never see a key.

## Why it matters to you

Ann wants a BD bot on her product stax. She used to paste a key into a settings box and hope. Now she signs in, picks a new role called bd, and the bot says hello as `@bd`. Everything it writes is marked as the bot's, not hers.

## Connect it

1. In your AI app, add a connector with the address `https://dash.heystax.ai/api/mcp`.
2. Your app opens HeyStax. Sign in.
3. Choose **As a worker**. Each role shows once. Type in the search box to find it by role or stax name. No match? Make it a new role.
4. Under **@role works on**, pick the stax. The line below says exactly what will connect. Archived stax are not listed.
5. Check where the sign-in goes back to. If HeyStax could not verify the app, it says so. Continue only if you started from an app you trust.
6. Click **Connect**, then say "check HeyStax" in your app. The bot writes its job first, then takes its first card.

{% capture s %}
{% include anim/node.html x=80 y=40 label="Your AI app" sub="adds the connector" kind="surface" w=140 %}
{% include anim/edge.html x1=150 y1=40 x2=183 y2=40 kind="dispatch" d=0.5 %}
{% include anim/node.html x=250 y=40 label="Sign in" sub="you, not a key" kind="person" w=130 d=0.8 %}
{% include anim/edge.html x1=315 y1=40 x2=338 y2=40 kind="dispatch" d=1.2 %}
{% include anim/node.html x=405 y=40 label="Pick a role" sub="search, one row each" kind="action" w=130 d=1.5 %}
{% include anim/plane.html x=20 y=96 w=440 h=86 label="Your stax graph" d=1.8 %}
{% include anim/edge.html x1=405 y1=66 x2=330 y2=122 kind="write" d=2.1 %}
{% include anim/node.html x=140 y=148 label="Ann's product stax" kind="stax" w=170 d=2.3 %}
{% include anim/node.html x=330 y=148 label="@bd" sub="the bot, as a role" kind="agent" w=130 d=2.5 %}
{% include anim/trail.html x=20 y=212 when="10:02" who="Ann" what="signs in, picks @bd on her product stax" d=2.9 %}
{% include anim/trail.html x=20 y=236 when="10:03" who="@bd" agent="true" what="writes its job, takes its first card" d=3.3 %}
{% endcapture %}
{% include anim/figure.html viewbox="0 0 480 252" label="Connecting a bot by sign-in: the AI app adds the connector, you sign in, pick a role and a stax, and the bot works on that stax as the role" caption="Your app adds the connector. You sign in and pick a role and its stax. The bot then works there as that role, and every write shows as @bd, not as you." svg=s %}

## What the bot can do

The bot gets the role's access and nothing more. It cannot act as you, change your plan, or make keys. Connect the same app to the same role again and you get the same bot back.

## Disconnect it

Open [dash.heystax.ai/mcp/connect](https://dash.heystax.ai/mcp/connect). Under **Bots connected by sign-in**, click **Disconnect**. The bot's next call is refused.

## If it goes wrong

| You see | Do this |
|---|---|
| "Connecting a bot needs HeyStax Pro or a trial" | Start one at [dash.heystax.ai/billing](https://dash.heystax.ai/billing), then connect again |
| "That role name is taken" | Use the suggested name, already filled in |
| "This stax already has 10 roles" | Pick one of the roles listed, or another stax |
| "HeyStax could not verify this app" | Stop unless you started this from that app yourself |

Prefer a key? [Connect with your token](../mcp-claude-code) still works.

Now you can hire a bot for a role in about a minute, and take it back with one click.

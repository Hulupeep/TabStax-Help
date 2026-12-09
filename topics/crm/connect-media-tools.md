---
title: Connect Postiz and HeyGen
parent: Run outreach with the CRM
nav_order: 10
---

# Connect Postiz and HeyGen {% include badge-partial.html %}

Two outside tools finish the work Content Intelligence starts. Postiz posts to your channels. HeyGen makes the short presenter clips that open and close a video.

You connect each one once. After that, your roles use them without you.

## Why it matters to you

Thursday, 16:40. The video is rendered and checked. It sits in a folder, because no role can post to TikTok, and the opening clip still needs your face.

Connect both, and the file goes from finished to posted with nobody passing it along.

## Connect Postiz

1. Sign in to Postiz and click **Add Channel** for each account: X, LinkedIn, Reddit, YouTube, TikTok, Instagram.
2. Copy your Postiz API key from Postiz settings.
3. On the worker machine, put it in `~/.config/postiz/.env` as `POSTIZ_API_KEY=...`. Never paste it into a card or a chat.
4. Your publisher role now posts to any connected channel.

Today X, LinkedIn, Reddit, Instagram, a YouTube channel and a TikTok Business account are connected. The first video post has not gone out yet.

## Connect HeyGen

HeyGen connects over MCP, so it spends your HeyGen plan's credits. You do not need HeyGen's developer API or its wallet. The Creator plan gives 600 credits a month.

Sign it in for both brains, so it works whether builds run on Codex or Claude.

1. **Codex**: on the worker machine, add the server to your Codex config, then run `codex mcp login heygen`. If you keep a separate Codex sign-in, put `CODEX_HOME=` that folder in front.
2. **Claude Code**: in the media role's folder, add the HeyGen MCP server, open `/mcp`, pick **heygen** and choose **Authenticate**.
3. Each one opens a HeyGen page in the browser on that machine. Click **Allow**. The Codex page names itself as a ChatGPT client: that is Codex, and it is safe.
4. The server address is `https://mcp.heygen.com/mcp/v1/`.

Both are signed in on the media machine. No clip has been made on a card yet.

## The limits it runs inside

- At most 2 avatar minutes per card. A slide or edit fix never re-renders the presenter.
- The script passes review before any avatar render.
- Each render logs its credits on the card.
- Your own face or voice only after you sign the consent card.

Now you can let a campaign go from idea to posted video, with your face on it, without touching a file.

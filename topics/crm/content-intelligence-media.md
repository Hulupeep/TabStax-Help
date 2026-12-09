---
title: Get media for every campaign
parent: Run outreach with the CRM
nav_order: 9
---

# Get media for every campaign {% include badge-partial.html %}

When a campaign starts, Content Intelligence decides what media it needs: a short video by default, or no video with a reason. Your media role then makes it on your own machine, at no cost per render.

## Why it matters to you

You launch a campaign on Monday. By Friday you notice it went out as plain text, because nobody thought to ask for a video.

Now the question is asked for you, every time, and an answer is required.

## How it works

1. A CRM campaign starts running.
2. Within the hour, @content-intelligence gets one **Plan media for** card.
3. It decides: a video, a carousel, audio, or `NO VIDEO:` with why.
4. Still undecided after 24 hours? Your Chief gets one alarm card a day.
5. A media role makes the file, and a second role checks it before it ships.

## What your media role can make

| Job | Toolkit |
|---|---|
| A product promo from real screenshots, cut to the beat | video-shotcraft |
| An explainer with captions and callouts, for Shorts, Reels or TikTok | HyperFrames or Remotion |
| A distinctive look: paper pop-up, tilt-shift, watercolour, isometric | Lemo-Opuscar style library |
| Precise diagrams, timelines and moving numbers | Manim |
| Cutting to music and timing captions to audio | librosa |
| A 3D product or scene | Blender, headless |

Every toolkit draws its frames from code on your own machine, so a render costs nothing and stays editable. One master is cut natively for each channel: 9:16 for TikTok and Reels, 16:9 for YouTube, a silent loop for a landing page.

The **media-toolkit** skill tells the role which one fits the job and the channel. **media-production** and **platform-native-craft** tell it how to hand back a finished file, and how to make each channel's version native rather than resized. Lemo-Opuscar's style notes are licensed for making our own films, not for republishing.

## The limits it runs inside

- Nothing that spends money or publishes runs from a listener: no cloud render, share or paid generation.
- Python runs only scripts in the media scripts folder, through `heystax media py`.
- Blender runs headless with render options only, from factory settings, through `heystax media blender`.
- A whole Blender scene the role wrote runs only through `heystax media blender-build`, in a locked box: no network, no home folder, no keys, one writable job folder, 20 minutes at most.

The skills are attached to the media roles and have not been used on a card yet. The toolkit install on the media machine is on a Chief card.

{% include badge-planned.html %}
**Coming next:** posting finished videos to TikTok and YouTube will go through Postiz once those channels are connected there.

To put you on screen and to post, [connect HeyGen and Postiz](connect-heygen-postiz.html).

Now you can launch a campaign and know its media has been decided, made and checked.

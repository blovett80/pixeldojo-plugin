---
name: pixeldojo-faceless-video
description: "Make a narrated faceless video (explainer, history, kids story) from one topic with PixelDojo: script, scene visuals, narration, music and one exported file. Use when the user wants a faceless video, a YouTube or TikTok explainer, or a narrated story."
---

# Faceless Video

Styles: `editorial-motion`, `paper-diorama`, `hand-drawn`, `storybook`, `poster-vector`, `soft-3d`. Engines: `still-motion` (cheapest, gently panned illustrations), `omni-draft` (fast motion preview), `omni-final` (full motion with sound).

1. Agree on the topic, length (60 to 300 seconds), `aspect` (`9:16` for Shorts, Reels and TikTok, `16:9` for YouTube), style and `category` (education, history, kids, storytelling).
2. Call `pixeldojo_episode` with `action: "create"`. It is free and returns an `episode_id` and a credit quote.
3. Show the quote and confirm.
4. Call `pixeldojo_episode` with `action: "produce"` and the `episode_id` about every 30 seconds. Each call advances one step (narration, scenes, music, export) and reports what it cost. Stop when it returns the video URL.
5. Deliver the URL. The episode is also saved to the user's My Media.

## Rules

- This skill drives the PixelDojo MCP server. If no `pixeldojo_*` tools are available, stop and tell the user to connect PixelDojo first: https://pixeldojo.ai/skills#install
- Every render spends the user's PixelDojo credits. Say what you are about to render and how many jobs before a batch, and confirm before anything the tool quotes above ~100 credits.
- A tool that returns a jobId is still running. Check it with `pixeldojo_status` (free); never resubmit, since every submission is charged.
- Output URLs are deleted one hour after they are made. Give the user the links and tell them to download what they keep. Films and episodes are the exception: they are saved to My Media.
- Images you pass in must be public http(s) URLs. For a local file, use `pixeldojo_upload` when it is available, otherwise ask the user for a hosted link.

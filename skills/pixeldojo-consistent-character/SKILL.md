---
name: pixeldojo-consistent-character
description: "Keep the same person or character across many images (scenes, outfits, angles) with PixelDojo. Use when the user wants a consistent character, a recurring mascot, an AI influencer, or the same face across a set of shots."
---

# Consistent Character

1. Collect every reference photo of the character (up to 9). Several angles hold the face far better than one.
2. Write the shot list: scene, pose, wardrobe, framing for each image. Confirm the count.
3. For each shot, call `pixeldojo_character` with the same `reference_image_urls` every time and the shot as `prompt`. The default model is `seedream-5`; use `google-nano-banana` if faces drift.
4. To animate a shot, pass its URL as `image_url` to `pixeldojo_generate` with `model: "seedance-2-5"`.
5. Deliver a table: shot, image URL.

## Rules

- This skill drives the PixelDojo MCP server. If no `pixeldojo_*` tools are available, stop and tell the user to connect PixelDojo first: https://pixeldojo.ai/skills#install
- Every render spends the user's PixelDojo credits. Say what you are about to render and how many jobs before a batch, and confirm before anything the tool quotes above ~100 credits.
- A tool that returns a jobId is still running. Check it with `pixeldojo_status` (free); never resubmit, since every submission is charged.
- Output URLs are deleted one hour after they are made. Give the user the links and tell them to download what they keep. Films and episodes are the exception: they are saved to My Media.
- Images you pass in must be public http(s) URLs. For a local file, use `pixeldojo_upload` when it is available, otherwise ask the user for a hosted link.

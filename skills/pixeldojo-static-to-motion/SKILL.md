---
name: pixeldojo-static-to-motion
description: "Animate a finished static ad or product image into a short motion ad with PixelDojo while keeping text and logos legible. Use when the user wants to animate an image, turn a static ad into a video, or add motion to a creative."
---

# Static to Motion

1. Get the image URL and what should move (product, liquid, fabric, background, camera).
2. Call `pixeldojo_generate` with `model: "seedance-2-5"`, `image_url`, `duration: 5` and `resolution: "720p"` for a cheap first pass. Prompt: the motion in one or two sentences, then `The headline, logo and button stay perfectly still and legible.`
3. Show the draft. When the user likes it, rerun the same prompt at `resolution: "1080p"` for the final.
4. If the provider refuses the image, retry once with `model: "wan-3-0-video"`.
5. Deliver the video URL.

## Rules

- This skill drives the PixelDojo MCP server. If no `pixeldojo_*` tools are available, stop and tell the user to connect PixelDojo first: https://pixeldojo.ai/skills#install
- Every render spends the user's PixelDojo credits. Say what you are about to render and how many jobs before a batch, and confirm before anything the tool quotes above ~100 credits.
- A tool that returns a jobId is still running. Check it with `pixeldojo_status` (free); never resubmit, since every submission is charged.
- Output URLs are deleted one hour after they are made. Give the user the links and tell them to download what they keep. Films and episodes are the exception: they are saved to My Media.
- Images you pass in must be public http(s) URLs. For a local file, use `pixeldojo_upload` when it is available, otherwise ask the user for a hosted link.

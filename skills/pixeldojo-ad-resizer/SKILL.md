---
name: pixeldojo-ad-resizer
description: "Adapt one static ad to other placements and aspect ratios (1:1 and 4:5 feed, 9:16 Stories and Reels, 16:9) with PixelDojo while keeping the copy and product clear. Use when the user needs an ad resized, reformatted, or adapted for more placements."
---

# Ad Resizer

1. Get the ad image URL and the placements needed. Default set: 1:1 feed, 4:5 feed, 9:16 Stories and Reels.
2. For each placement, call `pixeldojo_edit` with `model: "gpt-image-2-edit"`, the ad as `image_url`, `aspect_ratio` set to the placement, and a prompt like:
   `Adapt this ad for a {ratio} {placement}. Re-lay out the design for the new frame instead of cropping or stretching it. Keep every word, the product and the branding identical.`
3. For 9:16, add: `Keep all text and the button out of the top 14% and bottom 20% of the frame.` Those zones sit under the app's interface.
4. Check that no text was cut, reworded or duplicated. Rerun only the placements that fail.
5. Deliver a table: placement, ratio, image URL.

## Rules

- This skill drives the PixelDojo MCP server. If no `pixeldojo_*` tools are available, stop and tell the user to connect PixelDojo first: https://pixeldojo.ai/skills#install
- Every render spends the user's PixelDojo credits. Say what you are about to render and how many jobs before a batch, and confirm before anything the tool quotes above ~100 credits.
- A tool that returns a jobId is still running. Check it with `pixeldojo_status` (free); never resubmit, since every submission is charged.
- Output URLs are deleted one hour after they are made. Give the user the links and tell them to download what they keep. Films and episodes are the exception: they are saved to My Media.
- Images you pass in must be public http(s) URLs. For a local file, use `pixeldojo_upload` when it is available, otherwise ask the user for a hosted link.

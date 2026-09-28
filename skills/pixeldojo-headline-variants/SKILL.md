---
name: pixeldojo-headline-variants
description: "Produce several versions of a static ad with different headlines or calls to action for testing, using PixelDojo image edits. Use when the user wants headline, copy or CTA variants of an existing ad."
---

# Headline Variants

1. Get the ad image URL, the product, the audience and how many variants (default 4).
2. Write the headlines, each from a different angle: the main benefit, the pain it removes, proof (a number or result), curiosity, urgency. Match the original's length. Show them and let the user edit before rendering.
3. For each headline, call `pixeldojo_edit` with `model: "gpt-image-2-edit"`, the ad as `image_url`, and:
   `Replace the headline with exactly "{headline}". Same typeface, size, color and position. Change nothing else.`
4. Check the spelling of each result and rerun any that are off.
5. Deliver a table: variant label (A, B, C...), angle, headline, image URL, ready to paste into an ads manager.

## Rules

- This skill drives the PixelDojo MCP server. If no `pixeldojo_*` tools are available, stop and tell the user to connect PixelDojo first: https://pixeldojo.ai/skills#install
- Every render spends the user's PixelDojo credits. Say what you are about to render and how many jobs before a batch, and confirm before anything the tool quotes above ~100 credits.
- A tool that returns a jobId is still running. Check it with `pixeldojo_status` (free); never resubmit, since every submission is charged.
- Output URLs are deleted one hour after they are made. Give the user the links and tell them to download what they keep. Films and episodes are the exception: they are saved to My Media.
- Images you pass in must be public http(s) URLs. For a local file, use `pixeldojo_upload` when it is available, otherwise ask the user for a hosted link.

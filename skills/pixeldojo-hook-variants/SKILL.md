---
name: pixeldojo-hook-variants
description: "Make several versions of a product video ad that differ only in the opening 1 to 2 seconds, for hook testing, with PixelDojo. Use when the user wants hook variations, A/B test openers, or more video ad angles from one product."
---

# Hook Variants

1. Get the product: a `product_url`, or a `product_name` plus product image URLs. Pick an ad `style` for `pixeldojo_ad` (default `ugc-testimonial`; the catalog is at https://pixeldojo.ai/api/v1/marketing/presets).
2. Write 3 to 5 hooks, each one visual beat for the first 1 to 2 seconds, each a different angle: a problem shown, a surprising visual, a bold claim, social proof, a question. Show them with the total job count and confirm.
3. Call `pixeldojo_ad` once per hook. Keep the product, `style`, `aspect_ratio` (default 9:16), `script` and `duration` identical across calls and change only `hook`, so the test isolates the opener.
4. Poll any returned jobIds with `pixeldojo_status`.
5. Deliver a table: hook label, hook text, video URL.

## Rules

- This skill drives the PixelDojo MCP server. If no `pixeldojo_*` tools are available, stop and tell the user to connect PixelDojo first: https://pixeldojo.ai/skills#install
- Every render spends the user's PixelDojo credits. Say what you are about to render and how many jobs before a batch, and confirm before anything the tool quotes above ~100 credits.
- A tool that returns a jobId is still running. Check it with `pixeldojo_status` (free); never resubmit, since every submission is charged.
- Output URLs are deleted one hour after they are made. Give the user the links and tell them to download what they keep. Films and episodes are the exception: they are saved to My Media.
- Images you pass in must be public http(s) URLs. For a local file, use `pixeldojo_upload` when it is available, otherwise ask the user for a hosted link.

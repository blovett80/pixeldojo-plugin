---
name: pixeldojo-ugc-ad
description: "Make a UGC-style video ad (testimonial, unboxing, try-on, fit check, day in the life) for a product with PixelDojo. Use when the user wants a UGC ad, a creator-style video, a testimonial, an unboxing, or a virtual try-on."
---

# UGC Ad

Pick the `style` for `pixeldojo_ad` from the brief:

| Brief | style |
|---|---|
| Creator talks about the product | `ugc-testimonial`, `selfie-testimonial`, `direct-to-camera` |
| Unboxing | `unboxing-reveal`, `unboxing-asmr`, `mystery-box`, `pack-an-order` |
| Clothing on a person | `virtual-try-on`, `mirror-fit-check`, `pro-try-on`, `street-style` |
| Story or result | `day-in-the-life`, `before-after`, `the-gift`, `gadget-saved-me` |

Full catalog: https://pixeldojo.ai/api/v1/marketing/presets

1. Get the product: `product_url`, or `product_name` plus `product_image_urls`.
2. Optional: `character_image_urls` for a consistent presenter, `location_description` for the setting, and `script` for the exact spoken line (about 25 words fits 10 seconds). Without a script the presenter improvises.
3. Call `pixeldojo_ad` with `aspect_ratio: "9:16"` unless the user asks otherwise.
4. Poll a returned jobId with `pixeldojo_status`.
5. Deliver the video URL. Offer the hook-variants skill to test openers.

## Rules

- This skill drives the PixelDojo MCP server. If no `pixeldojo_*` tools are available, stop and tell the user to connect PixelDojo first: https://pixeldojo.ai/skills#install
- Every render spends the user's PixelDojo credits. Say what you are about to render and how many jobs before a batch, and confirm before anything the tool quotes above ~100 credits.
- A tool that returns a jobId is still running. Check it with `pixeldojo_status` (free); never resubmit, since every submission is charged.
- Output URLs are deleted one hour after they are made. Give the user the links and tell them to download what they keep. Films and episodes are the exception: they are saved to My Media.
- Images you pass in must be public http(s) URLs. For a local file, use `pixeldojo_upload` when it is available, otherwise ask the user for a hosted link.

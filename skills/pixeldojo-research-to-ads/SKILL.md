---
name: pixeldojo-research-to-ads
description: "Turn a product page into a first batch of static ad concepts across different angles, rendered with PixelDojo. Use when the user gives a product URL and wants ad ideas, angles, or a first set of creatives."
---

# Research to Ads

1. Call `pixeldojo_from_url` (free) with the product page to get the name, description and product images.
2. If you can browse, read the page, reviews and one or two competitors. Note who buys it, the pain it solves and the proof available.
3. Propose 3 or 4 angles. For each: audience, promise, headline (under 8 words), and the visual. Let the user pick and edit.
4. For each chosen angle, call `pixeldojo_edit` with `model: "gpt-image-2-edit"`, the product photos as `image_urls`, `aspect_ratio: "4:5"`, and a prompt describing the whole ad: layout, visual, the exact headline in quotes, and the CTA text.
5. Deliver a table: angle, headline, image URL. Offer the ad-resizer and headline-variants skills as next steps.

## Rules

- This skill drives the PixelDojo MCP server. If no `pixeldojo_*` tools are available, stop and tell the user to connect PixelDojo first: https://pixeldojo.ai/skills#install
- Every render spends the user's PixelDojo credits. Say what you are about to render and how many jobs before a batch, and confirm before anything the tool quotes above ~100 credits.
- A tool that returns a jobId is still running. Check it with `pixeldojo_status` (free); never resubmit, since every submission is charged.
- Output URLs are deleted one hour after they are made. Give the user the links and tell them to download what they keep. Films and episodes are the exception: they are saved to My Media.
- Images you pass in must be public http(s) URLs. For a local file, use `pixeldojo_upload` when it is available, otherwise ask the user for a hosted link.

---
name: pixeldojo-product-launch
description: "Create a product launch package (hero image, lifestyle shots and a vertical video) from one product URL with PixelDojo. Use when the user wants launch creatives, a product campaign, e-commerce imagery, or a full asset pack for a product."
---

# Product Launch Pack

1. Call `pixeldojo_from_url` (free) to check the product name, description and images come through. If the page has no product data, ask for a name and product image URLs instead.
2. Agree on `tone` (for example "premium minimalist"), the number of lifestyle `variants` (default 4), and whether to include a video (`videoMode`: `lifestyle`, `cgi`, `ugc`, or `skip`; `videoAspectRatio` default 9:16).
3. Call `pixeldojo_campaign` with `productUrl` (or `product`) and those settings.
4. If it hands back a `campaignId`, poll `pixeldojo_campaign_status` until every asset is done.
5. Deliver the hero, each lifestyle shot and the video as a list of URLs.

## Rules

- This skill drives the PixelDojo MCP server. If no `pixeldojo_*` tools are available, stop and tell the user to connect PixelDojo first: https://pixeldojo.ai/skills#install
- Every render spends the user's PixelDojo credits. Say what you are about to render and how many jobs before a batch, and confirm before anything the tool quotes above ~100 credits.
- A tool that returns a jobId is still running. Check it with `pixeldojo_status` (free); never resubmit, since every submission is charged.
- Output URLs are deleted one hour after they are made. Give the user the links and tell them to download what they keep. Films and episodes are the exception: they are saved to My Media.
- Images you pass in must be public http(s) URLs. For a local file, use `pixeldojo_upload` when it is available, otherwise ask the user for a hosted link.

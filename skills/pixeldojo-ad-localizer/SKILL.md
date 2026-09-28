---
name: pixeldojo-ad-localizer
description: "Translate and adapt static image ads into other languages and markets with PixelDojo, keeping the layout, product and brand intact. Use when the user wants an ad localized, translated, or adapted for a new country or market."
---

# Ad Localizer

1. Get the ad as an image URL and the target languages or markets. Ask whether the offer, price, currency or legal line changes per market.
2. Write the new copy yourself first. Adapt, do not translate word for word, and keep each line close to the original length so it fits the layout. Show the copy table to the user.
3. For each language, call `pixeldojo_edit` with:
   - `model`: `gpt-image-2-edit` (best at rendering exact text)
   - `image_url`: the original ad
   - `aspect_ratio`: the original ad's ratio
   - `prompt`: `Localize this ad into {language}. Replace the headline with exactly "{headline}" and the button with exactly "{cta}", in the same typeface, colors and layout. Keep the product, logo, imagery and background identical.`
4. Read every result back. If a word is misspelled, rerun that language with the exact text quoted again.
5. Deliver a table: language, final copy, image URL.

## Rules

- This skill drives the PixelDojo MCP server. If no `pixeldojo_*` tools are available, stop and tell the user to connect PixelDojo first: https://pixeldojo.ai/skills#install
- Every render spends the user's PixelDojo credits. Say what you are about to render and how many jobs before a batch, and confirm before anything the tool quotes above ~100 credits.
- A tool that returns a jobId is still running. Check it with `pixeldojo_status` (free); never resubmit, since every submission is charged.
- Output URLs are deleted one hour after they are made. Give the user the links and tell them to download what they keep. Films and episodes are the exception: they are saved to My Media.
- Images you pass in must be public http(s) URLs. For a local file, use `pixeldojo_upload` when it is available, otherwise ask the user for a hosted link.

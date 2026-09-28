---
name: pixeldojo-short-film
description: "Make a short film or music video from one idea with PixelDojo: screenplay, storyboard, clips with dialogue, soundtrack and a stitched export. Use when the user wants a short film, trailer, story video, or music video."
---

# Short Film

1. Call `pixeldojo_film` with `action: "plan"` (free): an `idea` of one to three sentences or a full `script`, a `length` (`30s`, `60s`, `2-3min`, `5min`), a `look` (for example `live-action`, `anime`, `noir`, `horror`, `sci-fi`, `3d-animation`) and an `aspect`.
2. Show the logline, shot list and cost estimate. Confirm before producing.
3. Call `action: "produce"` with the `film_id`, then `action: "status"` about every 30 seconds until it returns the film URL.
4. When a status reply includes a `music_job_id`, pass it back on the next status call. Leaving it out starts, and charges for, a new score.
5. Music video: pass `song_url` (the user's own PixelDojo upload, never a third-party link) and optional `lyrics` at the plan step, with a music look such as `rap-video` or `neon-club`.
6. Deliver the film URL. Finished films stay in the user's library.

## Rules

- This skill drives the PixelDojo MCP server. If no `pixeldojo_*` tools are available, stop and tell the user to connect PixelDojo first: https://pixeldojo.ai/skills#install
- Every render spends the user's PixelDojo credits. Say what you are about to render and how many jobs before a batch, and confirm before anything the tool quotes above ~100 credits.
- A tool that returns a jobId is still running. Check it with `pixeldojo_status` (free); never resubmit, since every submission is charged.
- Output URLs are deleted one hour after they are made. Give the user the links and tell them to download what they keep. Films and episodes are the exception: they are saved to My Media.
- Images you pass in must be public http(s) URLs. For a local file, use `pixeldojo_upload` when it is available, otherwise ask the user for a hosted link.

# PixelDojo plugin for Cursor and Grok Bot

<p align="center"><img src="assets/logo.png" alt="PixelDojo" width="128" height="128"></p>

Official [Cursor](https://cursor.com) and Grok Bot plugin for [PixelDojo](https://pixeldojo.ai): generate images, video, audio, ads and short films from your agent, across 145+ models.

It connects to PixelDojo's hosted MCP server at `https://pixeldojo.ai/mcp` and adds 11 workflow skills on top.

## Install

**Grok Bot:** Settings → Plugins → search **PixelDojo** → Add. Sign in to PixelDojo when the Authorize card appears.

**Cursor:** Customize → Marketplace → search **PixelDojo** → Add. A PixelDojo window opens on first use; sign in and click Approve.

Sign-in is OAuth, so there is no API key to copy. Renders use the credits on your PixelDojo account; checking a job, searching your library and reading a product page are free.

Until the listing is live, the same server works as a custom connector: ask Grok Bot to `Add a custom MCP server called pixeldojo at https://pixeldojo.ai/mcp`, or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "pixeldojo": { "url": "https://pixeldojo.ai/mcp" }
  }
}
```

## What you get

**The `pixeldojo` MCP server**, with tools for images (`pixeldojo_generate`, `pixeldojo_edit`, `pixeldojo_character`, `pixeldojo_upscale`), video (`pixeldojo_video`, `pixeldojo_storyboard`), audio (`pixeldojo_audio`), productions (`pixeldojo_ad`, `pixeldojo_campaign`, `pixeldojo_film`, `pixeldojo_episode`), and bookkeeping (`pixeldojo_status`, `pixeldojo_library`, `pixeldojo_from_url`, saved workflows).

**11 skills** that teach the agent whole jobs:

| Skill | What it does |
|---|---|
| `pixeldojo-ad-localizer` | Translate a static ad for a new market, keeping layout and brand |
| `pixeldojo-ad-resizer` | Re-lay out one ad for 1:1, 4:5, 9:16 and 16:9 placements |
| `pixeldojo-headline-variants` | Several versions of an ad with different headlines or CTAs |
| `pixeldojo-hook-variants` | Video ads that differ only in the first two seconds, for hook tests |
| `pixeldojo-static-to-motion` | Animate a static ad while the text stays legible |
| `pixeldojo-research-to-ads` | Product page in, a first batch of ad concepts out |
| `pixeldojo-ugc-ad` | Testimonial, unboxing, try-on and other creator-style video ads |
| `pixeldojo-faceless-video` | Narrated explainer with script, visuals, voice and music |
| `pixeldojo-short-film` | Short film or music video from one idea |
| `pixeldojo-consistent-character` | The same person across many shots |
| `pixeldojo-product-launch` | Hero image, lifestyle shots and a vertical video from one URL |

Every skill confirms before large renders, checks running jobs instead of resubmitting them, and reminds you that output links expire after an hour.

## Links

- Examples and setup for other agents: https://pixeldojo.ai/skills
- API docs: https://pixeldojo.ai/api-platform/documentation
- Support: support@pixeldojo.ai
- Privacy: https://pixeldojo.ai/privacy-policy · Terms: https://pixeldojo.ai/terms

## License

MIT

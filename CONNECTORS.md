# Connectors

This plugin lists four connectors. Installing the plugin does **not** force you
to connect any of them — they're what makes the plugin more powerful, and you
connect the ones you want. The plugin works on install with zero connectors for
everything except generating real images and auto-publishing.

## What each connector powers

| Connector | What it unlocks | Priority |
|-----------|-----------------|----------|
| **Blotato** | Branded post images and carousels (templated visuals), auto-publishing and scheduling to your channels, and organic performance data for `/review`. The core. | Essential |
| **Higgsfield** | AI-generated images for posts and short UGC/Reel/TikTok videos. | Optional |
| **Canva** | Brand-kit-locked carousel and graphic design, if your brand has a Canva brand kit. | Optional |
| **Meta / Facebook** | Paid-ad performance data fed into the `/review` improvement loop. | Optional |

Built-in web search powers `trend-research` with no connector at all.

## How to connect each tool

In Claude: Settings → Connectors → Add connector. If a tool isn't in the
catalog, choose "Add custom connector" and paste its MCP URL below.

| Connector | MCP URL |
|-----------|---------|
| Blotato | `https://mcp.blotato.com/mcp` |
| Higgsfield | `https://mcp.higgsfield.ai/mcp` |
| Canva | `https://mcp.canva.com/mcp` |
| Meta / Facebook | `https://mcp.facebook.com/ads` |

Each person authenticates with their own account. Nothing is shared between
users of the plugin.

## What works without any connector

Everything text-based: brand onboarding, all six writers, hooks, content
calendar, comment replies, trend research, and the carousel/visual *briefs*.
You only need a connector to (a) generate the actual image/video, or (b)
auto-publish. Without Blotato, `/publish` stops and asks you to connect it
rather than failing silently.

## Which skill uses which connector

- `visual-generator`, `carousel-builder` → Blotato (default), Higgsfield, or Canva
- `tiktok-writer` video asset → Higgsfield
- `/publish` → Blotato
- `performance-review` / `/review` → Blotato (organic), Meta/Facebook (paid)

## Swapping tools

The skills are written around capabilities (generate a visual, publish a post,
read performance), so a different publisher or image tool can be substituted by
editing `.mcp.json` and the connector names in the skill files.

## Notes

- **Publishing always pauses for approval.** Nothing is sent or scheduled until
  you see the exact copy, channel, visual, and time and say yes.
- **TikTok is manual.** Blotato can't auto-post TikTok — those go out by hand,
  optionally with a Higgsfield video.
- **Brand context is never baked into the plugin.** Each brand lives in its own
  Project; the voice lives in that Project's `brand-style.md`. Share the plugin
  freely; your brand and your connected accounts stay yours.

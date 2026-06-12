# Social Media Team

Your full content team in one Claude plugin: brand voice, platform-native
writers, AI-generated images and carousels, publishing, and a loop that learns
from your results.

Turn one piece of source content — a video transcript, a blog, a clip, or a
rough idea — into a week of platform-optimised posts that sound like your
brand, not generic AI. It writes for LinkedIn, X, Threads, Instagram and
TikTok, generates the actual post images and carousels, publishes, and learns
over time: feed back your best and worst performers and future drafts inherit
what works.

---

## Install (2 minutes)

You need a Claude account. No coding, no download of files — Claude pulls the
plugin straight from this repo.

1. **Open Claude** (desktop app or claude.ai).
2. Go to **Customize → Browse plugins → Add marketplace**.
3. Paste this and confirm:

   ```
   aiimpactagency/social-media-team
   ```

4. The **Social Media Team** plugin appears. Click **Install**.

That's it — you now have all 7 commands and 15 skills. Type `/` in Claude and
you'll see `/onboard`, `/repurpose`, `/calendar`, and the rest.

> **Updating:** when a new version ships, the marketplace shows an update — just
> click it. You never re-add the marketplace.

---

## First-time setup (do this once)

1. **Create a Project for your brand.** Your brand details live in *your*
   Project, never inside the plugin — so the plugin stays generic and safe to
   share, and your brand stays yours.
2. **Run `/onboard`.** It interviews you (or reads your site + a few sample
   posts) and writes a `brand-style.md` file that captures your voice. Every
   other skill reads from this so nothing sounds like generic AI.

That's the only required setup. You can start creating immediately.

---

## Start creating (works with zero connectors)

- **`/repurpose`** — paste a transcript, blog, or rough idea → get a week of
  native posts for every platform.
- **`/calendar`** — turn "post 3× a week on these themes" into a sequenced plan.
- **`/carousel`** — structure a branded carousel slide-by-slide.

All of the writing, planning, and strategy works **on install with nothing
connected.** Trend research even uses Claude's built-in web search — no setup.

---

## Connectors — optional power-ups you add yourself

The connectors are **not required** and **not included with anyone's account** —
they're extra tools you choose to connect using **your own** login. Installing
the plugin simply *lists* them so you can see what's available; it never
connects anything for you, and nothing of the plugin author's travels with it.

Connect a connector only when you want the feature it unlocks:

| Connector | What it unlocks | Needed for |
|-----------|-----------------|-----------|
| **Blotato** | Branded post images & carousels, auto-publishing/scheduling, organic stats | `/publish`, `/visual`, `/review` |
| **Higgsfield** | AI-generated images and short videos for Reels/TikTok | `/visual`, TikTok video |
| **Canva** | Brand-kit-locked carousel and graphic design | `/visual`, `/carousel` |
| **Meta / Facebook** | Paid-ad performance data for the improvement loop | `/review` (paid) |

**How to connect one:** In Claude, go to **Settings → Connectors → Add
connector**. If it's in the catalog, add it there. If not, choose **Add custom
connector** and paste its URL:

| Connector | MCP URL |
|-----------|---------|
| Blotato | `https://mcp.blotato.com/mcp` |
| Higgsfield | `https://mcp.higgsfield.ai/mcp` |
| Canva | `https://mcp.canva.com/mcp` |
| Meta / Facebook | `https://mcp.facebook.com/ads` |

Each person authenticates with their own account — nothing is shared between
users of the plugin. Full breakdown in [`CONNECTORS.md`](./CONNECTORS.md).

**Without any connector** you still get every writer, hooks, the calendar,
comment replies, trend research, and the carousel/visual *briefs*. You only
need a connector to (a) generate the real image/video, or (b) auto-publish.
`/publish` will simply pause and ask you to connect Blotato rather than failing.

---

## Commands

| Command | What it does | Connector? |
|---------|--------------|-----------|
| `/onboard` | Capture your brand voice into `brand-style.md`. | None |
| `/repurpose` | Turn one input into native posts for every platform. | None |
| `/calendar` | Build a sequenced content plan from cadence and pillars. | None |
| `/carousel` | Build a branded carousel and render the slide images. | Optional (visual) |
| `/visual` | Generate an on-brand image or video for a post or carousel. | Required (visual) |
| `/publish` | Publish/schedule approved posts via Blotato (approval gate). | Required (Blotato) |
| `/review` | Run the performance loop and append learnings. | Optional (stats) |

Nothing is ever posted or scheduled without your explicit approval.

## Skills

Brand: `brand-onboarding`. Hero: `repurpose-engine`. Writers:
`linkedin-writer`, `x-writer`, `threads-writer`, `instagram-writer`,
`tiktok-writer`, `newsletter-writer`. Visuals: `visual-generator`,
`carousel-builder`. Support: `hook-generator`, `content-calendar`,
`comment-reply-drafter`, `trend-research`, `performance-review`.

## The golden rule

Every skill checks for `brand-style.md` on invocation. If it's missing, it runs
`brand-onboarding` first. This keeps every draft brand-native instead of
generic.

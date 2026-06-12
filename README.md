# Social Media Team

Your full content team in one plugin: brand voice, platform-native writers,
AI-generated images and carousels, publishing, and a loop that learns from
your results.

Turn one piece of source content — a video transcript, a blog, a clip, or a
rough idea — into a week of platform-optimised posts that sound like your
brand, not generic AI. It writes for LinkedIn, X, Threads, Instagram and
TikTok, generates the actual post images and carousels through Blotato,
Higgsfield, or Canva, and publishes through Blotato. It runs a first-time
brand-onboarding interview that captures your voice into a brand file every
other skill reads from, and it learns over time: feed back your best and worst
performers and future drafts inherit what works.

## How to use it

1. **Create a Project per brand.** Your brand context lives in Project
   knowledge, never inside the plugin — so the plugin is safe to share.
2. **Run `/onboard` first.** It captures your voice into `brand-style.md`.
   Every other skill checks for this file and runs onboarding if it's missing.
3. **Run `/repurpose`** and paste a transcript, blog, or idea to get a week of
   cross-platform drafts.
4. **Connect the tools you want** (see `CONNECTORS.md`) to generate images and
   publish, then run `/publish`. Nothing sends without your explicit approval.
5. **Run `/review`** with your post results to teach the plugin what works.

## Commands

| Command | What it does |
|---------|--------------|
| `/onboard` | Capture your brand voice into `brand-style.md`. |
| `/repurpose` | Turn one input into native posts for every platform. |
| `/calendar` | Build a sequenced content plan from cadence and pillars. |
| `/carousel` | Build a branded carousel and render the slide images. |
| `/visual` | Generate an on-brand image or video for a post or carousel. |
| `/publish` | Publish/schedule approved posts via Blotato (approval gate). |
| `/review` | Run the performance loop and append learnings. |

## Skills

Brand: `brand-onboarding`. Hero: `repurpose-engine`. Writers:
`linkedin-writer`, `x-writer`, `threads-writer`, `instagram-writer`,
`tiktok-writer`, `newsletter-writer`. Visuals: `visual-generator`,
`carousel-builder`. Support: `hook-generator`, `content-calendar`,
`comment-reply-drafter`, `trend-research`, `performance-review`.

## Connectors

The plugin lists four connectors so any user can see what to add. None are
forced — connect the ones you want:

- **Blotato** — post images, carousels, auto-publishing, organic stats. The core.
- **Higgsfield** — AI images and short videos for Reels/TikTok.
- **Canva** — brand-kit design.
- **Meta / Facebook** — paid-ad performance for the review loop.

Built-in web search powers trend research with zero setup. Everything
text-based works with no connector at all; you only need one to generate real
images/video or to auto-publish. See `CONNECTORS.md` for the full breakdown.

## The golden rule

Every skill checks for `brand-style.md` on invocation. If it's missing, it
runs `brand-onboarding` first. This keeps every draft brand-native instead of
generic.

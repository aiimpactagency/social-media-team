---
name: tiktok-writer
description: Draft TikTok scripts and captions — hook in 2 seconds, 30-60s target, retention structure, pattern interrupt, CTA. Output is for manual posting (most publishers can't auto-post TikTok) or pairing with a generated video asset. Use when drafting TikTok content, standalone or via the repurpose-engine, or when the user says "write a TikTok script".
---

# TikTok writer

Write TikTok scripts built for retention from the first frame.

## Before drafting

Read `brand-style.md` for voice, pillars, and banned words. Read
`performance-log.md` if present.

## Script structure

- **Hook in 2 seconds.** First spoken line and first on-screen text both have
  to stop the scroll. Use `hook-generator` for options.
- **Target 30 to 60 seconds.** Tight. Cut anything that doesn't keep them
  watching.
- **Retention structure.** Open a loop, deliver in steps or beats, pay it off
  at the end. Add a pattern interrupt mid-video (a turn, a reveal, a "but
  here's the thing").
- **On-screen text.** Suggest the key text overlays alongside the spoken
  lines.
- **CTA.** One line at the end — follow, try it, comment.

## The manual-post caveat

State this in the output: most publishers cannot auto-post to TikTok, so this
script is for posting by hand, or for generating a video via `visual-generator`
(Higgsfield `generate_video`) and posting that. Do not route TikTok into
`/publish` as if it will auto-send.

## Output

Deliver the script as spoken lines with on-screen text suggestions, plus a
short caption.

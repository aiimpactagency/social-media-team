---
description: Turn one input into a week of platform-native posts.
---

Run the `repurpose-engine` skill on the source content in $ARGUMENTS (a video
transcript, blog, clip notes, or rough idea the user pasted).

First check for `brand-style.md` — if it's missing, run `brand-onboarding`
before drafting. Read `performance-log.md` if it exists and apply its
learnings.

Extract 3 to 6 core ideas, assign each to its best-fit platforms, and draft
each natively using the matching writer skill (`linkedin-writer`,
`x-writer`, `threads-writer`, `instagram-writer`, `tiktok-writer`) with
`hook-generator` for openers. Avoid copy-paste feel across platforms.

Group the drafts by platform, ready to review. Then offer to build a carousel
from the strongest idea (`/carousel`) or publish the approved set
(`/publish`). Do not publish from here without the publish approval gate.

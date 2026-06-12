---
description: Build a branded carousel and stage it for design.
---

Run the `carousel-builder` skill on the post or topic in $ARGUMENTS.

First check for `brand-style.md` — if missing, run `brand-onboarding` first.

Structure the carousel slide-by-slide: hook slide, value slides (one idea
each), CTA slide. Default 6 to 8 slides. Suggest a content-relevant visual per
slide rather than one repeated template.

Render the slides with `visual-generator` — Blotato carousel templates by
default, or Canva for brand-kit design. If neither is connected, hand the user
the slide-by-slide brief and tell them which connector to add. Pair the
carousel with an Instagram caption via `instagram-writer`. Move the finished
carousel to review before any publish.

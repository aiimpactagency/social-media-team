---
name: carousel-builder
description: Structure a branded carousel slide-by-slide (hook slide, value slides, CTA slide) and generate the actual slide images via a connected visual tool (Blotato carousel templates or Canva). Use when the user asks for a carousel, "slides", "make this a carousel", or "/carousel".
---

# Carousel builder

Turn a post or topic into a branded carousel: structured slide copy, then the
rendered slide images, not just a brief.

## Before drafting

Read `brand-style.md` for voice, pillars, banned words, and visual rules.
Read `performance-log.md` if present.

## Slide structure

- **Slide 1 — hook.** The reason to swipe. Big, specific, scroll-stopping.
  Use `hook-generator` if needed.
- **Slides 2 to N — value.** One idea per slide. Short headline plus one or
  two supporting lines. Keep copy tight; the design carries it.
- **Final slide — CTA.** One clear action: follow, save, comment, link.

Default to 6 to 8 slides. Fewer for a quick tip, more only when each slide
still earns its place. Never split one idea across two slides.

## Vary the visual per slide

Design a content-relevant visual per slide (a diagram, a stat block, a
before/after, a checklist) rather than the same template on every slide.

## Always write the copy and brief first

Whatever happens next, first produce the slide-by-slide copy and the visual
brief below. That's useful on its own and is the input to rendering.

## Then check connection and offer to render

Check whether a visual connector's tools are actually available this session
(Blotato via `blotato_create_visual`, or Canva via `generate-design`). Then:

- **If connected** — don't render silently. Confirm first, e.g. "The slide
  copy's ready. You've got Blotato connected, want me to generate the 6 slide
  images now?" On yes, render via `visual-generator` (Blotato carousel
  templates by default, passing per-slide copy; Canva for brand-kit design),
  poll until done, and return the slide image URLs.
- **If not connected** — say so and name the fix, e.g. "Here's the full slide
  copy and brief. To generate these as finished images, connect **Blotato**
  (branded carousels) or **Canva** (brand-kit design) and I'll render them.
  Want the brief for now, or to connect one?"

Brief format (also the handoff if rendering manually):

```
Slide 1 (hook): [headline] | visual: [suggestion]
Slide 2: [headline] / [body] | visual: [suggestion]
...
Slide N (CTA): [headline + action] | visual: [suggestion]
Brand: pull colours, fonts, logo from brand-style.md / brand kit.
```

## Output

Return the ordered slide image URLs (or the brief if not rendered) and pair
the carousel with an Instagram caption via `instagram-writer`. Move the
finished carousel to review. It only goes to `/publish` after the images are
rendered and approved.

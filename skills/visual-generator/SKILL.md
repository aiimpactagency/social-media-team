---
name: visual-generator
description: Generate the image or graphic that goes with a post or carousel using a connected visual tool — Blotato (branded infographic/carousel templates), Higgsfield (AI image/video), or Canva (brand-kit designs). Use when a post or carousel needs a visual, when the user says "make an image for this", "generate the graphic", "create the carousel images", or whenever repurpose-engine, carousel-builder, or /publish needs artwork.
---

# Visual generator

Produce the actual image that ships with a post, not just a brief. Most social
posts need a visual to perform, so offer one by default and generate it
through whatever visual tool the user has connected.

## Step 1 — check what's actually connected

Detect connection by tool availability in this session, not by assuming. A
connector is connected only if its tools are present — Blotato if
`blotato_create_visual` is callable, Higgsfield if `generate_image` is, Canva
if `generate-design` is. If none of those tools are available, treat it as
nothing connected and go to the fallback (Step 4).

| Connector | Best for | Key tools |
|-----------|----------|-----------|
| Blotato | Branded infographics, quote cards, news-style cards, and full carousels from templates. Default for on-brand social graphics. | `blotato_list_visual_templates`, `blotato_create_visual`, `blotato_get_visual_status` |
| Higgsfield | AI-generated photographic/illustrative images and UGC-style video (TikTok/Reels). | `generate_image`, `generate_video` |
| Canva | Brand-kit-locked designs when the brand has a Canva brand kit. | `generate-design`, `export-design` |

If more than one is connected, pick by intent: infographic/carousel → Blotato;
photo/illustration or video → Higgsfield; brand-kit design → Canva. Tell the
user which you're using and why before generating.

## Step 2 — read the brand

Read `brand-style.md` for colours, fonts, logo handle, and visual rules so the
image looks on-brand. Read `performance-log.md` if a visual style has won.

## Step 3 — generate

**Blotato (single image or carousel):**
1. Call `blotato_list_visual_templates` and choose a template that matches the
   content (infographic for how-to, quote card for a take, news card for a
   launch, carousel template for slides). Do not hardcode template IDs.
2. Call `blotato_create_visual` with the chosen template and a descriptive,
   on-brand prompt (and per-slide copy for carousels).
3. Poll `blotato_get_visual_status` until done; capture the image URL(s).

**Higgsfield (AI image or video):** `generate_image` for a still,
`generate_video` for a short UGC/Reel/TikTok clip. Capture the media URL.

**Canva:** generate or autofill from the brand kit, then `export-design`.

## Step 4 — fallback when nothing is connected

If no visual connector is present, do not silently skip and do not pretend you
generated anything. Say it plainly and offer the choice, e.g.:

> "I've written the visual brief below. To turn this into a finished image I'd
> need a visual tool connected. Connect **Blotato** (branded graphics and
> carousels), **Higgsfield** (AI images/video), or **Canva** (brand-kit
> design) and I'll generate it. Want the brief for now, or to connect one and
> have me create it?"

Then produce the design brief so they have something usable either way.

## Output

Return the image URL(s) plus a one-line note of the tool and template used.
Hand the URL(s) to `/publish` to attach when scheduling, or to the user to
download. For carousels, return the ordered set of slide image URLs.

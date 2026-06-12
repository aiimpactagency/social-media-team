---
description: Publish or schedule approved posts via Blotato.
---

Publish reviewed, approved posts through Blotato (the connected publisher).

## Flow

1. **Gather the post(s)** named in $ARGUMENTS — copy plus any visual. If an
   image-led post (Instagram, or a carousel) has no visual yet, generate one
   first with `visual-generator`; don't publish image posts without an image.
2. **List target accounts** with `blotato_list_accounts` to get the platform
   account IDs the user wants to post to.
3. **APPROVAL GATE — required.** Show the user, for each post: the final copy,
   the target channel(s), the attached image/carousel, and the schedule time.
   Then stop and ask for an explicit "yes, publish". Do not call any Blotato
   write tool until they confirm.
4. **Publish** with `blotato_create_post`, attaching the visual media URL(s)
   from `visual-generator`. To schedule, set the requested time; to post now,
   say so. Confirm back the post status with `blotato_get_post_status`.

## Rules

- If Blotato is not connected, tell the user to add it (it's listed in this
  plugin's connectors) and stop — do not attempt to send.
- TikTok generally cannot be auto-posted via Blotato. Mark TikTok items as
  manual; hand the user the script and any generated video instead.
- Carousels must have rendered slide images first; render via
  `visual-generator`/`carousel-builder` before publishing, or move to review.
- Newsletters are sent from the brand's own email tool, never through here.
- Never schedule content that has not been reviewed and approved in session.

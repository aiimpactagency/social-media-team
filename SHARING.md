# Sharing this plugin via a marketplace

This folder is both the plugin and a one-plugin marketplace. Distributing it as
a marketplace (instead of an uploaded file) is the proper way to share it, and
it's what makes the directory show the connector list like Anthropic's
Small Business plugin.

## What's in here

- `.claude-plugin/plugin.json` — the plugin manifest
- `.claude-plugin/marketplace.json` — the marketplace manifest (lists this plugin, `source: "./"`)
- `.mcp.json` — the four connectors (Blotato, Higgsfield, Canva, Meta/Facebook)
- `skills/`, `commands/` — the team
- `README.md`, `CONNECTORS.md` — docs

## Publish it (one time)

1. Create a new GitHub repo, e.g. `social-media-team`.
2. Put the entire contents of this folder at the repo root and push:

   ```
   git init
   git add .
   git commit -m "Social Media Team plugin + marketplace"
   git branch -M main
   git remote add origin https://github.com/<your-username>/social-media-team.git
   git push -u origin main
   ```

## How you (and anyone you share with) install it

1. In Claude: Customize → Browse plugins → Add marketplace.
2. Paste the repo: `<your-username>/social-media-team` (or the full GitHub URL).
3. The marketplace appears with **Social Media Team** inside it. Install it.
4. Open the plugin — the **Connectors** tab now lists Blotato, Higgsfield,
   Canva, and Meta/Facebook for the user to connect (none are forced).

## To share

Send people the repo name and tell them to do the three "install" steps above.
Each person connects their own accounts and runs `/onboard` first to capture
their own brand voice. Nothing of yours travels with the plugin except your
name as the author.

## Updating later

Bump the `version` in both `.claude-plugin/plugin.json` and the plugin entry in
`.claude-plugin/marketplace.json`, push to GitHub, and users get the update
from the marketplace.

# Sloppreme (sloppreme)

Rebrand of Pumpkin Art Co (2026-12-02): unhinged, funny graphic tees. Store source of truth lives OUTSIDE this
repo, in `CLIPPING/sloppreme/` (start with its `README.md`). English, US audience.

The Halloween carousels were removed at the rebrand (pending ones deleted, posted history kept in
`posts/posted-oct.json`, its post ids still say `pumpkinartco/...` in Neon). New carousels: to be made per
collection.

## Series `status` (automatic, 2026-12-07)
Single image posts made by `CLIPPING/sloppreme/tools/sloppreme_status_posts.mjs` (scheduled task "Sloppreme
Status Posts", every 5 min) from the photos Carlos drops in `CLIPPING/sloppreme/status_inbox/`. Copy queue:
`posts/status.json` (written by the tool, `date` field = posting day). Renders: `out/status/<slug>/{ig,tt}/01.*`.
**Copyright rule (CLIPPING/sloppreme/IMAGE_RULE.md item 3): nobody opens, previews or resizes these images,** not
even a script: `scripts/build-index.mjs` lists the brand in `NO_DECODE` (preview + thumb = the original, hardlinked;
fingerprint from size + mtime). Don't hand-edit `status.json` or `out/status/`; use the tool (`--remove <slug>`).

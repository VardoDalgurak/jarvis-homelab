# Photo gallery and restored community/support links

Follow-up to the 2026-12-03 public website renewal. This supersedes the earlier report's statements about personal photos and JavaScript.

## Changes

- The owner explicitly authorized all four supplied personal photos. Optimized JPEG copies are published only on dalgurak.info, under the story heading, as small informal cards. Originals remain untouched.
- Hover enlarges thumbnails; clicking opens an accessible native dialog with close button, Escape handling and focus restoration. Captions are translated into ES, EN, Norwegian Bokmal and RU.
- Context menu and dragging are suppressed only within the gallery. This is a deterrent, not download protection: public images can still be saved or captured.
- Restored the original Instagram, Discord, Flickr and GitHub links on both websites. Restored GoFundMe as a prominent voluntary-support card and added a navigation link to the section in all four languages.
- Original campaign: https://gofund.me/778e57dbd . No donation transaction was performed.
- Only one local gallery script is allowed on dalgurak.info; no analytics or tracking script was added. Private controls remain separate.

## Verification

28 production checks passed: all four language pages on each site match local output byte-for-byte; styles, logo, robots and sitemap match; restrictive CSP remains present; missing and private-looking public paths return 404; Jarvis language redirect works; private chat still redirects to Cloudflare Access.

All four production gallery dialogs opened and loaded their larger images (widths 750, 750, 494 and 1000). At 390px viewport, document width is 390px. Earlier local desktop/mobile checks covered dialog closing and restored focus. Social destinations were recovered from the original backup rather than guessed. External account availability and donation checkout were not tested.

## Release and recovery

Dalgurak production deployment: dpl_6hioA9yobztNBCf7qsbtD99hbaQn. Cloudflare confirmed a successful production upload of the updated jarvis-public-renewal.zip; production byte comparisons passed afterward.

Original deployment rollback references remain in the initial report. Local output ZIPs now include this follow-up. Build order for the current local sources: build.mjs, gallery.mjs, social.mjs. Preserve the optimized story assets when rebuilding.

# Bomb98: agent notes

Static archive of the 1998 BOMB site on bunny.net (details: [README.md](README.md)). Its framed
window (`site/index.htm`: OS-style frames, `?os=` and `?device=` overrides, title sync, mobile
landscape) is the pattern reused by [Made99](../Made99) (`site/site.html`).

- Before modernising an old site, find what modern browsers dropped:
  `git grep -il "window.open\|<applet\|document.layers\|#include"`.
- Java applets run with CheerpJ, which needs HTTP Range requests and `.shtml` served as HTML:
  preview with `npx http-server site` (or the repository's preview script), not
  `python3 -m http.server`, which has no Range support and offers `.shtml` as a download.
- The deployed site was not checked after the merges of 2026-11-23 (iframe, applets, archive
  list): check the live pages before relying on them.

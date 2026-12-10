# Fonts

**In use**

- `newsreader-var.woff2`: headlines (Newsreader, regular weight). Closest free match we found to the serif Citadel uses.
- `newsreader-italic.woff2`: the one italic phrase in each headline (Newsreader Italic, pinned to its display size so the file is 63KB, not 147KB).
- `figtree-var.woff2`: captions, small labels, nav and buttons (Figtree).
- `jost-var.woff2`: every paragraph and intro line (Jost, 400). Darren asked for Futura Std Book (2026-12-06), which is paid; Jost is the free Futura look-alike. To use the real one, license a webfont, drop the woff2 here and put it first in `--para` in `css/style.css`.
- `dm-sans-var.woff2`: menu, buttons, tags, labels and footer (DM Sans).

All three are under the SIL Open Font License 1.1, which allows self-hosting and redistribution,
so they can sit in this public repo. The license texts are `OFL-Newsreader.txt` and
`OFL-Jost.txt` and `OFL-DMSans.txt`. Keep them next to the font files. Files are the latin subset, straight
from Google Fonts, not modified.

**Not in use**

`figtree-var.woff2` (and `OFL-Figtree.txt`) and `newsreader-italic.woff2` are unused since 2026-12-05.

The six `cabinet-grotesk-*.woff2` and `satoshi-*.woff2` files are left over from the first
design. Nothing loads them. They come from Fontshare (ITF Free Font License v2.0), whose
section 02 is unclear about public repositories, so they should be removed from the repo.

**Why not Citadel's exact fonts**

Citadel uses Signifier (Klim Type Foundry) for headlines and TT Commons (TypeType) for body.
Both are paid. To use them, license them and drop the woff2 files in here.

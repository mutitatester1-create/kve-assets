# Stickers: sources and licences

All stickers come from Google's Noto Emoji projects, plus one public-domain flag. None of them are
GIPHY, Tenor or Pinterest content, brand logos, film, cartoon or game characters, or celebrity images.
Per-file details (licence, author, source URL, credit line, keywords) are in `meta.json`.
Licence texts are in `licenses/`.

Static stickers were rendered from the Noto SVG sources to 256x256 PNG with transparency
(cairosvg at 512 px, then Pillow LANCZOS). Animated stickers were resized from the 512x512 originals to
256x256, reduced to about 16 fps (every second frame, same loop length) and re-encoded as animated WebP
(loop forever, every file 3.1 s or shorter and under 400 KB). Each one has a first-frame
PNG thumbnail, `<slug>.thumb.png`.

| Pack | Author | Licence | Source page | Files |
|---|---|---|---|---|
| Animated Noto Emoji | Google | CC-BY-4.0 | https://googlefonts.github.io/noto-emoji-animation/ (files: `https://fonts.gstatic.com/s/e/notoemoji/latest/<codepoint>/512.webp`) | 114 animated (`animated/`) |
| Noto Emoji (2D SVG) | Google | Apache-2.0 | https://github.com/googlefonts/noto-emoji/tree/main/2D/svg | 471 static |
| region-flags (in Noto Emoji) | Wikimedia Commons, via region-flags | Public domain (`LicenseRef-Public-Domain`) | https://github.com/googlefonts/noto-emoji/blob/main/third_party/region-flags/svg/KH.svg | 1 static (`khmer/cambodia-flag.png`) |

## Licence notes

- **Noto Emoji images: Apache-2.0.** The noto-emoji README says that tools and most image resources are
  Apache 2.0, and only the font files are OFL. `2D/svg/LICENSE` carries the Apache 2.0 notice. We rendered
  from those SVGs. Apache 2.0 allows commercial use. Keep the licence and notice (`licenses/noto-emoji-Apache-2.0.txt`)
  and say that the files were changed (rendered and resized). No on-screen credit is required, but a
  courtesy line in the credits screen is recommended: "Emoji stickers: Noto Emoji by Google (Apache License 2.0)."
- **Animated Noto Emoji: CC BY 4.0.** The project's FAQ answers "Can I use these animated assets
  commercially?" with: Animated Noto Emoji is licensed under CC BY 4.0. Attribution is required. Every
  `animated/*` entry in `meta.json` has a `credit` field. The credits screen should show:

  > Animated emoji: Animated Noto Emoji by Google, licensed under CC BY 4.0
  > (https://creativecommons.org/licenses/by/4.0/). Resized and re-encoded.

- **Flag of Cambodia: public domain.** region-flags' LICENSE says the flags were taken from Wikipedia and
  checked to be public domain or exempt from copyright. KH is not on its list of exceptions. There is no SPDX id
  for "public domain", so `meta.json` uses `LicenseRef-Public-Domain`. No attribution is required.

## Categories

| Folder | Static | Animated |
|---|---|---|
| animated | 0 | 114 |
| faces | 84 | 0 |
| love | 35 | 0 |
| party | 27 | 0 |
| hands | 33 | 0 |
| animals | 49 | 0 |
| food | 52 | 0 |
| travel | 54 | 0 |
| objects | 50 | 0 |
| arrows-shapes | 70 | 0 |
| khmer | 18 | 0 |
| **Total** | **472** | **114** |

## Not included

- OpenMoji (CC BY-SA 4.0, share-alike, which is not allowed).
- Skin-tone and gender variants. Only the default yellow or neutral emoji are included.
- Country flags other than Cambodia. Noto's flag emoji PNGs are not in the repo as SVG. Only generic
  flags (chequered, triangular, white) are included.
- Animated emoji whose loop is longer than 3 s: holding back tears, vomiting, melting face, skull,
  snowflake, unicorn and speech balloon. Their static versions are included.
- Elephant and money bag have no animated version in Noto, so they are static only.
- Unicode has no durian emoji, so there is no durian sticker. No sticker shows Angkor Wat itself.
  The temple sticker is the generic Hindu temple emoji (U+1F6D5), and the tuk-tuk is the auto rickshaw
  emoji (U+1F6FA).

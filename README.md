# dearmorning-content

Content for the Dear Morning Android app, served with GitHub Pages at
https://gou77gou77-ops.github.io/dearmorning-content/

- `manifest.json`: the only address the app knows. It lists the pictures and
  files and gives `asset_base_url` / `font_base_url`, so the content can move
  to another host by changing this file alone.
- `backgrounds/`, `thumbs/`: card pictures (1080x1350 WebP) and 360px thumbnails
- `phrases/<language>.json`, `holidays/<year>.json`: checked by SHA-256 in the app
- `fonts/<sha256>.ttf`: card fonts, checked by SHA-256 in the app

Files are published by `scripts/publish_content.py` in the app repository.
Do not edit by hand.

## Fonts

The font files are unmodified copies of the files Google Fonts serves
(`https://fonts.gstatic.com/s/a/<sha256>.ttf`), named by their SHA-256.
Every font here is licensed under the **SIL Open Font License, Version 1.1**;
each family's license, with its copyright notice, is in `fonts/OFL-<Family>.txt`.
The fonts are not sold on their own; they are used to draw greeting cards in the app.

| Family | Weight | File | License | Source |
|---|---|---|---|---|
| Nanum Myeongjo | 700 | `fonts/511242e4f704….ttf` | [OFL-NanumMyeongjo.txt](fonts/OFL-NanumMyeongjo.txt) | [Google Fonts](https://fonts.google.com/specimen/Nanum+Myeongjo) · [google/fonts ofl/nanummyeongjo](https://github.com/google/fonts/tree/main/ofl/nanummyeongjo) |
| Nanum Pen Script | 400 | `fonts/a6f42f80952b….ttf` | [OFL-NanumPenScript.txt](fonts/OFL-NanumPenScript.txt) | [Google Fonts](https://fonts.google.com/specimen/Nanum+Pen+Script) · [google/fonts ofl/nanumpenscript](https://github.com/google/fonts/tree/main/ofl/nanumpenscript) |
| Gaegu | 400 | `fonts/da0cb2317686….ttf` | [OFL-Gaegu.txt](fonts/OFL-Gaegu.txt) | [Google Fonts](https://fonts.google.com/specimen/Gaegu) · [google/fonts ofl/gaegu](https://github.com/google/fonts/tree/main/ofl/gaegu) |
| Noto Sans JP | 600 | `fonts/e99a54bd88d3….ttf` | [OFL-NotoSansJP.txt](fonts/OFL-NotoSansJP.txt) | [Google Fonts](https://fonts.google.com/specimen/Noto+Sans+JP) · [google/fonts ofl/notosansjp](https://github.com/google/fonts/tree/main/ofl/notosansjp) |
| Noto Sans JP | 700 | `fonts/74823fedeaaa….ttf` | [OFL-NotoSansJP.txt](fonts/OFL-NotoSansJP.txt) | [Google Fonts](https://fonts.google.com/specimen/Noto+Sans+JP) · [google/fonts ofl/notosansjp](https://github.com/google/fonts/tree/main/ofl/notosansjp) |
| Noto Serif JP | 700 | `fonts/d7562516b859….ttf` | [OFL-NotoSerifJP.txt](fonts/OFL-NotoSerifJP.txt) | [Google Fonts](https://fonts.google.com/specimen/Noto+Serif+JP) · [google/fonts ofl/notoserifjp](https://github.com/google/fonts/tree/main/ofl/notoserifjp) |
| Klee One | 600 | `fonts/1d3d56cc146e….ttf` | [OFL-KleeOne.txt](fonts/OFL-KleeOne.txt) | [Google Fonts](https://fonts.google.com/specimen/Klee+One) · [google/fonts ofl/kleeone](https://github.com/google/fonts/tree/main/ofl/kleeone) |
| Yomogi | 400 | `fonts/248551e84125….ttf` | [OFL-Yomogi.txt](fonts/OFL-Yomogi.txt) | [Google Fonts](https://fonts.google.com/specimen/Yomogi) · [google/fonts ofl/yomogi](https://github.com/google/fonts/tree/main/ofl/yomogi) |
| Noto Sans Devanagari | 600 | `fonts/99b84a1d75ca….ttf` | [OFL-NotoSansDevanagari.txt](fonts/OFL-NotoSansDevanagari.txt) | [Google Fonts](https://fonts.google.com/specimen/Noto+Sans+Devanagari) · [google/fonts ofl/notosansdevanagari](https://github.com/google/fonts/tree/main/ofl/notosansdevanagari) |
| Noto Sans Devanagari | 700 | `fonts/addd6707b4f2….ttf` | [OFL-NotoSansDevanagari.txt](fonts/OFL-NotoSansDevanagari.txt) | [Google Fonts](https://fonts.google.com/specimen/Noto+Sans+Devanagari) · [google/fonts ofl/notosansdevanagari](https://github.com/google/fonts/tree/main/ofl/notosansdevanagari) |
| Noto Serif Devanagari | 700 | `fonts/28ea663c77e4….ttf` | [OFL-NotoSerifDevanagari.txt](fonts/OFL-NotoSerifDevanagari.txt) | [Google Fonts](https://fonts.google.com/specimen/Noto+Serif+Devanagari) · [google/fonts ofl/notoserifdevanagari](https://github.com/google/fonts/tree/main/ofl/notoserifdevanagari) |
| Kalam | 400 | `fonts/51dfc2750ae2….ttf` | [OFL-Kalam.txt](fonts/OFL-Kalam.txt) | [Google Fonts](https://fonts.google.com/specimen/Kalam) · [google/fonts ofl/kalam](https://github.com/google/fonts/tree/main/ofl/kalam) |
| Amita | 400 | `fonts/c64cbfa2902d….ttf` | [OFL-Amita.txt](fonts/OFL-Amita.txt) | [Google Fonts](https://fonts.google.com/specimen/Amita) · [google/fonts ofl/amita](https://github.com/google/fonts/tree/main/ofl/amita) |
| Noto Serif | 700 | `fonts/1cff8098b873….ttf` | [OFL-NotoSerif.txt](fonts/OFL-NotoSerif.txt) | [Google Fonts](https://fonts.google.com/specimen/Noto+Serif) · [google/fonts ofl/notoserif](https://github.com/google/fonts/tree/main/ofl/notoserif) |
| Dancing Script | 400 | `fonts/14e256280323….ttf` | [OFL-DancingScript.txt](fonts/OFL-DancingScript.txt) | [Google Fonts](https://fonts.google.com/specimen/Dancing+Script) · [google/fonts ofl/dancingscript](https://github.com/google/fonts/tree/main/ofl/dancingscript) |
| Patrick Hand | 400 | `fonts/309ba7d5200f….ttf` | [OFL-PatrickHand.txt](fonts/OFL-PatrickHand.txt) | [Google Fonts](https://fonts.google.com/specimen/Patrick+Hand) · [google/fonts ofl/patrickhand](https://github.com/google/fonts/tree/main/ofl/patrickhand) |

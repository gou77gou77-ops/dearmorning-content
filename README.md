# dearmorning-content

Content for the Dear Morning Android app, served with GitHub Pages at
https://gou77gou77-ops.github.io/dearmorning-content/

- `manifest.json`: the only address the app knows. It lists the pictures and
  files and gives `asset_base_url` / `font_base_url`, so the content can move
  to another host by changing this file alone.
- `backgrounds/`, `thumbs/`: card pictures (1080x1350 WebP) and 360px thumbnails
- `phrases/<language>.json`, `holidays/<year>.json`: checked by SHA-256 in the app
- `fonts/<sha256>.ttf`: card fonts (SIL Open Font License), checked by SHA-256

Files are published by `scripts/publish_content.py` in the app repository.
Do not edit by hand.

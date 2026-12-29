# Brand assets checklist

Staged on 29 December 2026 from the live site: https://agenticbotshq.com/assets/logos/brand.svg and https://agenticbotshq.com/assets/logos/brand-512.png. `icon-400.png` was resized from the 512×512 PNG for Cline. Forge is still checking the square icon assets; replace these files only if it changes the final marks.

| File | Required by | Spec | Status |
| --- | --- | --- | --- |
| `assets/icon.svg` | Cursor / Grok Bot marketplace (logo must be a square SVG or PNG on a background plate); `.cursor-plugin/plugin.json` references `assets/icon.svg` | Square SVG, logo on a background plate | [x] Staged and checked |
| `assets/icon-512.png` | Official MCP Registry icon (optional), Claude plugin icon (`.claude-plugin/plugin.json` references `./assets/icon-512.png`), OpenAI logo and composer icon (`plugin.json` references `./assets/icon-512.png`), general listings | Square 512×512 PNG | [x] Staged and checked |
| `assets/icon-400.png` | Cline MCP Marketplace | Exactly 400×400 PNG | [x] Staged and checked |

## Checks before committing

- [x] Each file is square: SVG viewBox 512×512, PNGs 512×512 and 400×400.
- [x] The mark sits on a purple background plate. The plate has rounded corners, so the four corners outside it are transparent.
- [x] PNG files are the exact pixel size listed, under 5 MiB, and no larger than 4096 px on a side.
- [x] The SVG is well-formed and has no scripts, external links, or embedded raster images.
- [x] File names match exactly, because the manifests reference them by relative path.

## Public source

The public listing logos are the files named on https://agenticbotshq.com/setup/. The earlier briefing paths `/brand/icon.svg`, `/brand/icon-512.png`, and `/brand/icon-400.png` are not used by the live site.

# Source build instructions (AMO source package)

This repository contains the complete source needed to reproduce the
`claude-paper-webthemes` extension package.

## Requirements

- Python 3.10 or newer (standard library only — no pip/npm packages needed)
- No network access is required

## Build

From the repository root:

```bash
python3 build.py
```

This creates:

- `dist/` — unpacked unsigned extension (contains `manifest.json` at its root)
- `dist/claude-paper-webthemes-<version>.xpi` — unsigned XPI

The submitted XPI is the contents of `dist/` zipped with `manifest.json` at
the archive root.

## What the build script generates

`build.py` is a deterministic, non-minifying generator:

- extracts the `--claude-*` palette variables and paper texture SVGs from
  `palette.css` and injects them into the tokenized theme CSS
  (`themes/*.css` → `dist/themes/*.css`);
- serializes the theme registry and CSS into `dist/generated/themes.js`;
- fills `src/manifest.template.json` with the extension metadata from
  `themes.json`;
- copies the remaining static extension sources from `src/` into `dist/src/`;
- zips `dist/` into `dist/claude-paper-webthemes-<version>.xpi`.

No minification, bundling, obfuscation, template engine, or remote code is
used. All runtime JavaScript is plain readable source in `src/`.

## Source layout

- `build.py` — deterministic build script
- `themes.json` — extension metadata and theme registry
- `themes/*.css` — theme CSS sources
- `src/` — manifest template, content/background/shared JS, popup,
  Lumen/Folio new-tab pages and icons
- `palette.css` — shared palette variables and paper texture sources
- `design/icon.aseprite` — pixel-art icon source (24×24, 4 layers);
  `src/icons/icon-48.png` and `src/icons/icon-96.png` are nearest-neighbour
  exports at 2× and 4×
- `LICENSE` — GPL-3.0-only license text

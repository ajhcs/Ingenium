# Local SVG packs

Open `createSvgPackLibrary({manifestPath,parserDir?})` from `src/catalog/svg-packs.mjs`. `search({query,category,tag,offset,limit})` pages metadata (1–32 entries, default 12). `categories()` returns frequencies and `refresh()` clears the snapshot. Inferred tags come from names.

`inspect({id})` checks the selected SVG against [static SVG admission](assets.md#svg-admission) and verifies the complete notice. Entries marked `metadata-only` or `redistribution-prohibited` allow browsing only.

- `preview({ids,outputDir})` creates a local gallery of 1–12 distinct selections with notices.
- `acquire({id,selected:true,customize?,outputDir})` preserves original, safe and derived SVGs, notice, selection and provenance. Both operations need new directories.
- Omit `customize` when `editingAllowed` is false. Otherwise [symbol controls](package-sources.md) support width and height (1–2,048), `color` (`#RRGGBB` for existing `currentColor` only) and `strokeWidth` (0–16 for explicit strokes). Fixed fills and paths stay intact.

A local `ingenium-svg-pack/1` manifest contains `id`, `title`, `version`, HTTPS `sourceURL`, `license` (`file`, `sha256`, `spdx`, `scope`) and 1–50,000 entries. Each entry needs a unique `id` and `title`. Available entries require `sha256` and either a relative `file` or `blob:{file,offset,length}`. Per-entry licenses override the pack notice. Preserve hashed `upstreamOriginal` and `normalization` files separately when supplied.

Use canonical files under a trusted single owner, lossless UTF-8 including any BOM, and no symlinks. Limits are 8 MiB per manifest, 512 KiB per SVG, 100–65,536 bytes per notice, 64 KiB per preparation record and 16,000,000 bytes per blob.

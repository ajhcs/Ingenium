# Local illustrations and repeatable tiles

Open 1–8 local manifests with `createItemLibrary({sources, parserDir?})` from `src/items/index.mjs`. For an unprepared Fluent Emoji Flat illustration or Hero Patterns tile, see [source preparation](item-preparation.md). Keep third-party source packages and private receipts outside Git.

- `discover({kind?,query?,limit?})` searches metadata by ID or title. Choose `illustration` or `texture`, a query up to 128 characters and a limit of 1–32 (default 12).
- `inspect({sourceId,assetId})` checks hashes of the selected SVG and rights evidence. It returns `palette`, `viewBox` and `previewSVG`. Use the discovery result's `id` as `assetId`.
- `acquire({sourceId,assetId,selected:true,outputDir,recolor?,background?})` writes a new directory under an existing canonical parent. Map up to 16 exact, case-insensitively unique hex fill or stroke values from `palette` to `#RRGGBB`. The preview alone uses `background` (default `#ffffff`).

Inspection and acquisition require [static SVG admission](assets.md#svg-admission) with saxes 6.0.0. Discovery works without it. Keep `original.svg`, `derived.svg`, verbatim `RIGHTS-EVIDENCE.txt`, `ATTRIBUTION.txt` and the file hashes in `provenance.json` together. Check `preview.html` for visible changes and tile seams. Textures repeat in CSS. SVG patterns, gradients, masks, filters and transforms remain unsupported.

## Manifest

This synthetic example shows the required fields. Replace placeholders with actual source, notice and SHA-256 values.

```json
{
  "schema": "ingenium-items/1",
  "id": "original-study",
  "kind": "texture",
  "title": "Original synthetic tile",
  "sourceURL": "https://example.test/source",
  "version": "original-v1",
  "rights": {
    "license": "MIT",
    "author": "Original author",
    "licenseURL": "https://example.test/license",
    "evidenceURL": "https://example.test/license",
    "evidenceFile": "LICENSE.txt",
    "evidenceSHA256": "REPLACE_WITH_ACTUAL_64_HEX_HASH",
    "scope": "Explain exactly which source and version this notice covers."
  },
  "assets": [{
    "id": "tile", "title": "Original tile", "file": "tile.svg",
    "sha256": "REPLACE_WITH_ACTUAL_64_HEX_HASH",
    "sourceURL": "https://example.test/tile.svg",
    "sourceNote": "Explain extraction, source identity and any unknown upstream version."
  }]
}
```

Each UTF-8 manifest (128 KiB maximum) has a unique source ID and 1–64 unique asset IDs. Use relative paths inside a trusted source directory without symlinks or competing writers. Limit SVGs to 512 KiB and rights evidence to 100–65,536 bytes.

The adapter accepts `MIT` and `CC-BY-4.0` declarations with HTTPS links. Preserve all applicable notices, author credit, source and license links, and modification details. Describe uncertainties in `rights.scope` and `assets[].sourceNote`. A package license alone cannot establish artwork rights or trademark permission.

In the earlier Fluent rocket study, Microsoft commit `1ffb34c752ecf5d402f04cfb4b392c77f57c54bc` identified the notice only. The artwork release remained unknown. For Steve Schoger's Anchors Away tile at `6a2ed74a6910a8b1095d15dd31f7f3f0188517ad`, the [Hero Patterns website](https://heropatterns.com/) supplied the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) declaration. The retained snapshot excludes the full legal text.

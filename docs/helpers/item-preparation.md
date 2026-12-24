# Prepare a local illustration or tile

Use `node tools/prepare-item-source.mjs preparation.json` with an existing Fluent Emoji Flat package or Hero Patterns tile and retained rights evidence. This offline helper creates one [item manifest](items.md). Relative paths resolve from the working directory, including paths inside the config. The CLI prints a JSON receipt. The same operation is available as `runPreparationCli(args)`.

```js
import { prepareItemSource } from './tools/prepare-item-source.mjs';
import { createItemLibrary } from './src/items/index.mjs';
const prepared = await prepareItemSource(config);
const library = createItemLibrary({ sources: [prepared.manifestPath], parserDir: config.parserDir });
const detail = await library.inspect({ sourceId: config.source, assetId: config.assetId });
```

## Configuration

Use only the common fields and the selected source's fields. Files must be regular local files without symlink ancestors or concurrent writers. Use lowercase hexadecimal for SHA-256 digests (64 characters) and commits (40). The CLI reads up to 64 KiB of UTF-8 JSON.

| Field | Value |
| --- | --- |
| `source` | `fluent` or `hero` |
| `assetId` | Lowercase letters and digits in hyphen-separated groups, up to 100 characters |
| `title` | Nonblank, up to 128 characters |
| `rightsEvidenceFile`, `rightsEvidenceSHA256` | Retained document (100–65,536 bytes) and expected digest |
| `rightsScope` | What the evidence covers and what remains unknown, 1–650 characters |
| `outputDir` | New directory under an existing canonical parent |
| `parserDir` (optional) | Existing npm directory containing `node_modules/saxes` 6.0.0 if unavailable locally |

The helper checks [static SVG admission](assets.md#svg-admission) and writes `original.svg`, verbatim `rights-evidence.txt`, `manifest.json` and a hash receipt in `preparation.json`. A failed write can leave partial output. Keep acquisition receipts separately. Local hashes cannot establish origin, license applicability or release binding.

## Fluent illustration

- `packageDir` points to `@iconify-json/fluent-emoji-flat` 1.2.6. The helper verifies pinned `package.json`, `info.json` (64 KiB each), `icons.json` (10,000,000 bytes) and both MIT declarations. It reads collection data without executing it.
- `utilsDir` points to `@iconify/utils` 3.1.7. Preparation verifies the package and static imports (64 KiB per file) before running `getIconData`, `iconToSVG` and `iconToHTML` for the selected icon or alias. Here `original.svg` is the helper-generated SVG.
- `rightsCommit` identifies the retained Microsoft LICENSE snapshot only. Preserve the full notice and record any unknown artwork release in `rightsScope`.

## Hero tile

Supply `svgFile` (original SVG up to 512 KiB), `svgSHA256` and `sourceCommit`. The helper preserves the caller's mapping to `sschoger/hero-patterns/svg/ASSET.svg` without contacting the repository.

Retain the [Hero Patterns site](https://heropatterns.com/) declaration for Steve Schoger and [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The repository commit alone gives no license evidence. The earlier full legal text request returned HTTP 403. Identify the site snapshot accurately and record missing evidence in `rightsScope`.

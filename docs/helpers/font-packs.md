# Local font packs

Use `createFontPackLibrary({manifestPath})` from `src/catalog/font-packs.mjs` for a trusted local pack. Construction performs no I/O. The async methods work offline without registering fonts. With the [Hack pack](bundled-resources.md) available, inspect a specific face from the helper root.

```js
import { createFontPackLibrary } from './src/catalog/font-packs.mjs';
const pack = createFontPackLibrary({ manifestPath: 'src/resources/packs/hack/manifest.json' });
const page = await pack.search({ family: 'Hack', weight: 400 });
const id = 'hack-regular-woff2';
const face = await pack.inspect({ id });
```

- `capabilities()` reports identity, counts, limits and formats.
- `search({query?,family?,style?,weight?,format?,offset=0,limit=12})` returns `entries`, `total` and `nextOffset`. Limit is 1–32. Query up to 128 characters against ID, family or declared PostScript name. Family matches exactly ignoring case. Other filters match exactly.
- `details({id})` returns declared face and notice metadata. Neither search nor details reads font or notice bytes.
- `inspect({id})` checks canonical paths, lengths, SHA-256 and container structure. Read `verified` for measured identities. Family and PostScript names remain declarations.
- `acquire({id,selected:true,outputDir,controls?})` verifies the selection before creating a fresh directory under an existing canonical parent. It writes the unchanged font, original manifest, all associated notices as raw bytes, `source.json`, `provenance.json`, `font.css` and `preview.html`. Inspect any partial output after an error.

## Version 1 manifest

Use a UTF-8 JSON object up to 2 MiB with `schemaVersion: 1`, `id`, `provider`, `version`, `commit`, `fonts` (1–10,000 entries) and `notices` (up to 10,000). IDs use lowercase alphanumeric segments separated by hyphens.

| Entry | Required fields |
| --- | --- |
| Every face | `id`, `family`, `style` (normal, italic or oblique), integer `weight` (1–1,000), `format`, `sourceURL`. Optional `postScriptName`. |
| Local face | Also `path`, `sha256`, `bytes` and `noticeIds` linking 1–32 distinct notices. Format is `woff2` or `truetype`. |
| Metadata only | Set `acquired:false` and omit `path`. Also allows `opentype` and `collection`. Inspection and acquisition throw `not-acquired`. |
| Notice | `id`, `path`, `sha256`, `bytes`, `license`, `sourceURL`. Each notice may contain up to 64 KiB. |

Use pack-relative paths without traversal, backslashes or symlink components, actual byte counts and 64 lowercase hexadecimal SHA-256 digits. Check rights per face. The presence of license labels cannot establish permission.

## Preview and verification

WOFF2 checks headers and block bounds up to **512 KiB**, without decompression. Standalone TrueType checks the SFNT signature, table directory, tags and aligned nonoverlapping ranges up to 8 MiB. Neither verifies glyphs, shaping, checksums or sanitation. Inspect actual font use and fallback in the rendered specimen.

Only these finite preview controls are accepted. Defaults appear in parentheses.

- `fontSizePx` 8–160 (32), `lineHeight` 0.8–3 (1.5)
- `letterSpacingEm` −0.1–0.5 (0), `previewWidthPx` 240–2,000 (900)

The CSS uses the selected style and weight. Binary edits, variable instancing, subsetting and format conversion are outside this helper.

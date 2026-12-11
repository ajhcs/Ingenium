# Select one resource offline

Run these ES module examples from a [Node 22+ helper root](capabilities.md) with the relevant pack. The guidance ZIP omits helpers. If a pack is unavailable, continue with supplied assets where the brief allows.

A connector search returns both schematic and physical artwork. Match the intended representation by ID.

```js
import {searchTaskResources, inspectTaskResource, acquireTaskResource}
  from './src/resources/index.mjs';
const page = await searchTaskResources({query:'connector', sourceIds:['cse-selected'], limit:4});
const chosen = page.entries.find(entry => entry.assetId === 'elec-connector-schematic');
if (chosen) {
  const detail = await inspectTaskResource(chosen);
  console.log(detail.assetId, detail.sourceRevision);
} else {
  console.log(page.sources, page.nextOffset);
}
```

Check `sources` for missing data. If another page helps and `nextOffset` is non-null, pass it as `offset` (limit 1–64). Export one item with its inspected revision and hash in a new directory under an existing canonical parent.

```js
const d = await inspectTaskResource({providerId:'recipes', assetId:'doc-title'});
await acquireTaskResource({
  selection:{providerId:d.providerId, assetId:d.assetId,
    sourceRevision:d.sourceRevision, originalSHA256:d.sourceDetails.sha256},
  selectors:{controls:{title:'Remote station operating specification'}},
  outputDir:'/existing-parent/new-title',
});
```

Take `originalSHA256` from `s = d.sourceDetails` and pass edits in `selectors.controls`.

| Provider | Hash | What can change |
| --- | --- | --- |
| `recipes` | `s.sha256` | Document, chart, diagram or illustration fields allowed by `edit` |
| `textures` | `s.sha256` | [Tile controls](textures.md), including `seed` for seeded grain |
| `hack`, `cse-fonts`, `liberation-sans` | `s.sha256` | [Specimen typography](font-packs.md), preserving binaries |
| `cse-selected` | `s.selectedSource.sha256` | `scale` (0.5–2) and `ink` (#RRGGBB) for supported dark strokes and fills |
| `palettes` | `s.provenance.selectedFileSha256` | Omit controls for exact Radix colors or set `replacements` by token ID (#RRGGBB) |
| `materials` | `s.declarationSHA256` | [CSS declaration controls](materials.md) |
| `atomic-ui` | `s.selectedFiles.find(f => f.file === s.styles[0]).sha256` | [Component controls](ui.md). The hash identifies one stylesheet only. |

**Recipes.** Omitting controls applies the example edit. For subsequent changes, edit permitted fields under `current` in `examples/<id>.json`, preserving `original` and `edit`. Run the delivered README command and inspect `revised.svg` for wrapping, units, labels and directed relationships. Document fields accept up to 60 characters each.

**CSE.** The larger `cse` metadata catalog requires `selectors.cseRuntimeDir`. Bundled `cse-selected` works independently. Keep `original.svg` and notices. For seven live-text items, retain the separate fonts and `font-provenance.json`. Their `qualificationScope` covers `derived.svg` only. Five replace Arial with Liberation Sans, leaving historical appearance unverified. Artwork selection establishes no model semantics.

**Icons.** For [installed icons](bundled-resources.md) use the returned `route` for `openResourceLibrary`, tool selectors and exact acquisition arguments. Task search and inspection return metadata only. Check availability and notices before use.

Keep source, current editable values, derivatives and full notices together. Check [qualification](https://github.com/ajhcs/Ingenium/blob/main/docs/api/resources.md) for the exact operation. Stale inputs invalidate prior evidence.

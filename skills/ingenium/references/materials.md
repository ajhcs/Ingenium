# CSS gradients and noise

Use the bundled Open Props 1.7.23 data for `gradient-1` through `gradient-30` or `noise-1` through `noise-5`. For editable geometry or letterforms, see [digital textures](textures.md).

```js
import { openResourceLibrary } from './src/resources/index.mjs';
const materials = await openResourceLibrary({id:'materials'});
materials.discover({query:'noise'});
const detail = await materials.inspect({id:'noise-1'});
const source = materials.select({id:'noise-1'});
const edited = materials.customize(source, {
  background:'#f0eee8', tileSize:128, opacity:0.4,
});
await materials.acquire({selection:edited, outputDir:'/existing-parent/new-material'});
```

Discovery filters by substring (up to 100 characters). Inspection verifies pinned metadata, stylesheet and MIT notice. Use the returned controls.

- Set a `#RRGGBB` background, integer tile size of 32–512 CSS pixels and opacity in the range `0 < opacity ≤ 1`.
- For gradients, `recolor` maps up to eight distinct hex stops from `detail.palette` to six-digit hex colors. Preserve each source spelling apart from case. Named colors, `rgba()` stops and noise cannot be recolored. Arbitrary CSS and URLs are unsupported.

`render({selection})` returns source, CSS and HTML in memory. Acquisition writes a new directory with the exact selected declaration and empty `--gradient-space` dependency in `original.css`, plus `material.css`, editable `source.json`, `preview.html`, `LICENSE.open-props.txt` and `provenance.json`.

Inspect repetition and text contrast across the visible gradient at delivery size. A single solid pair cannot characterize it. The noise images use inline SVG `feTurbulence` outside static-icon admission.

## Explicit local package

Use `createMaterialLibrary({packageDir})` from `src/materials/index.mjs` or configure `{"packageDir":"relative/open-props-package"}` relative to the config file. Supply a saved selection or `{"id":"gradient-4","controls":{"opacity":0.7}}`.

```sh
ingenium materials capabilities CONFIG.json
ingenium materials discover CONFIG.json noise
ingenium materials inspect CONFIG.json gradient-4
ingenium materials acquire CONFIG.json SELECTION.json NEW_OUTPUT_DIR
```

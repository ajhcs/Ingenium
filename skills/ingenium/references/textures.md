# Original digital textures

Choose a repeating construction by its behavior at delivery size. Fine lines can alias. Grain repeats a finite field. In `woven-grid`, even densities continue the alternating bands across tile boundaries and odd densities reset them. Inspect the tile and the repeated field.

| Ingenium category | Constructors |
| --- | --- |
| `geometric-repetition` | `dot-screen`, `parallel-hatch`, `crosshatch`, `woven-grid` |
| `typographic-repetition` | `repeated-authored-letterform` uses an original monoline N without a font |
| `procedural-surface` | `seeded-grain` copies edge particles periodically |

```js
import { discoverTextures, selectTexture, customizeTexture, writeTexture } from './src/textures/index.mjs';
discoverTextures({category:'geometric-repetition', query:'hatch'});
const source = selectTexture('parallel-hatch');
const texture = customizeTexture(source, {
  tileSize:128, density:10, ink:'#6b342b', background:'#f7f1e7',
});
await writeTexture({source, texture, outputDir:'/existing-parent/new-texture'});
```

Discovery filters by query (up to 100 characters), category and exact authored tag. `createTexture({id,...parameters})` accepts integer `tileSize` 32–256, integer `density` 2–16 and opaque `#RRGGBB` ink and background. Only `seeded-grain` accepts a 32-bit unsigned `seed` (default 1, zero allowed).

`exportTexture(record,{format})` returns SVG, JSON or CSS text. `writeTexture` requires the direct parent or unchanged record as `source`. It writes original and edited SVG and JSON, `texture.css`, `preview.html`, the MIT notice and provenance in a new directory.

Run `ingenium textures discover` or `ingenium textures export SPEC.json NEW_OUTPUT_DIR`.

```json
{"id":"parallel-hatch","parameters":{"tileSize":64,"density":8},"customize":{"ink":"#6b342b","tileSize":128}}
```

Vocabulary draws on Alex Hass, *Design Elements, Design Principles, and Compositional Organization* (2015), chapter 3, pp. 50–51. The constructions are original. Physical properties, print suitability and engineering meaning require separate evidence.

# Local palettes and shapes

`src/palettes/index.mjs` exposes 16 light and dark [Radix Colors](https://www.radix-ui.com/colors/docs/overview/installation) 3.0.0 scales across blue, gray, red, amber, green, teal, violet and slate. Inspection checks the original CSS and package MIT notice against `source/provenance.json`. Each scale exposes 12 opaque sRGB tokens. The retained CSS also contains P3 overrides, which the token API omits.

```js
import {
  discoverPalettes, inspectPalette, selectPalette, customizePalette,
  generatePalette, paletteContrast, contrastCandidates, exportPalette,
} from './src/palettes/index.mjs';

discoverPalettes({ query: 'blue', mode: 'light' });
const source = inspectPalette('radix-blue-light');
const selected = selectPalette(source.id, { tokens: ['blue-1', 'blue-9', 'blue-12'] });
const edited = customizePalette(selected, {
  id: 'studio-accent', replacements: { 'blue-9': '#006c70' },
});
const candidates = contrastCandidates(edited, { background: 'blue-1', minimum: 4.5 });
const check = paletteContrast(edited, {
  foreground: 'blue-9', background: 'blue-1', fontSizePx: 16, fontWeight: 400,
  target: 'sample-body', scope: { profile: 'desktop', state: 'default' },
});
const css = exportPalette(edited, { format: 'css', prefix: 'studio' });
const ramp = generatePalette({ id: 'warm-study', from: '#fff8eb', to: '#683815', steps: 12 });
```

Select all tokens or a unique, nonempty subset. Give a derivative its own ID and replace existing tokens with `#RRGGBB`. IDs, token names and prefixes match `^[a-z][a-z0-9-]{0,63}$`. Derivatives preserve the license, parent token hash and change history.

`contrastCandidates` sorts by measured ratio. Use final font metrics with `paletteContrast` for an AA text check of a solid pair. A missing metric returns an error. For gradients, images or transparency, inspect the actual composition.

`generatePalette` interpolates 2–64 steps (default 12) in encoded sRGB, rounded to 8 bits. Tokens start at `step-1`. Perceptual uniformity and contrast need separate checks. Generated records use `NOASSERTION` for rights.

`exportPalette` returns JSON, CSS variables or editable SVG as text, retaining notices and provenance. To write all three, run `ingenium palettes export SPEC.json NEW_OUTPUT_DIR`. The CLI also supports `ingenium palettes discover blue` and `ingenium palettes inspect radix-blue-light`.

```json
{"id":"radix-blue-light","select":{"tokens":["blue-1","blue-9","blue-12"]},"customize":{"id":"study-teal","replacements":{"blue-9":"#006c70"}}}
```

## Shapes

`src/shapes/index.mjs` exports `discoverShapes`, `createShape`, `customizeShape` and `exportShape` for original circle, ellipse, rectangle, triangle, hexagon and star geometry. Customization records the parent hash.

Run `ingenium shapes discover` or `ingenium shapes create PARAMETERS.json NEW_OUTPUT_DIR`. Dimensions range from 8 to 2,048, paints accept `#RRGGBB` or `none`, and stars take 3–12 points. Limit stroke width to a quarter of the shorter side and fit corner radii inside the stroke.

```json
{"id":"star","width":200,"height":200,"fill":"#006c70","stroke":"#17283a","strokeWidth":2,"starPoints":7}
```

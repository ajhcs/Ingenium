# Original font proofs and vector operations

For existing faces use [font packs](font-packs.md) or [resource routes](resource-libraries.md). The optional Node and Python helper builds one original demonstration face, normalizes simple SVGs and combines paths.

## Run a selected operation

```js
import { runFontVector } from './src/font-vector/index.mjs';
const python = '/absolute/path/to/isolated/bin/python';
const probe = await runFontVector({ python });
if (probe.status === 'pass') {
  const proof = await runFontVector({
    python, operation: 'font-demo', outputDir: '/existing/parent/new-proof'
  });
  console.log(proof.status);
}
```

`capabilities` is the default. Missing tools report `not-run`. Incompatible versions and build failures report `error`. A `pass` covers only the operation run. Every build needs a new output directory under an existing parent. Use owned sources and paths without symlinks. Failed writes may leave partial output.

The core helper includes the Python backend and [wheel lock](https://github.com/ajhcs/Ingenium/blob/main/tools/font-vector/requirements-linux-py312.lock). **Use the full checkout for font builds.** They also read `examples/font-vector/`, omitted from the prepared core archive. For the combined proof run `node examples/font-vector/build-study.mjs NEW_DIRECTORY EXISTING_PYTHON`.

For authorized setup in an isolated CPython 3.12 Linux x86_64 environment, run `python -m pip install --only-binary=:all: --require-hashes -r tools/font-vector/requirements-linux-py312.lock`. Other platforms require reviewed wheel hashes. Keep dependency notices. The wrapper installs nothing. Its Linux worker limits are 25 seconds wall time, 15 seconds CPU, 512 MiB address space and 4 MiB per file. Use trusted inputs only.

## Ingenium Grid Proof Regular

`font-demo` creates an editable UFO3 master. `compile-font` takes its edited UFO directory as `sourcePath`. Both produce a static TTF, features, license, metrics and shaping reports, HTML proof and receipt with hashes.

- The 45 encoded characters are A–Z, 0–9, space, `. , - ! ?`, lowercase f and i, and combining acute U+0301 tested on A. The 48 glyphs include `.notdef`, `f_i` and the unencoded composite `Aacute`.
- Keep the required identities, mappings, components, anchors, kerning groups, advances and feature source intact. Metrics are 1,000 UPM, cap height 700, x-height 500, ascender 900, descender −200 and line gap 100. The compiler rejects malformed outlines, component cycles and external feature includes.
- HarfBuzz checks the delivered TTF with kerning, ligature and mark features toggled. Check AV (−80 units), fi and the acute on A in the 16/24/48/96 CSS px proof. Verify the embedded font hash, cmap and actual custom font used per proof node through browser developer tools. Font readiness alone can hide fallback. Compilation and table inspection do not include OTS or Fontspector sanitation.

## Vector inputs

Pass a single regular file up to 1 MiB as `sourcePath`. Keep the exported original beside the derivative.

- `normalize` needs an SVG namespace and explicit `viewBox`. Use finite geometry, solid paints and a rectangular user-space clip in `defs` if needed. Limits are 2,048 nodes and depth 24. Text, CSS, DTDs, external references, images, scripts, masks, filters and complex clips are refused. Both input and output are checked. PicoSVG rounds to three decimals. Compare `original.svg` and `normalized.svg` at delivery size, especially rounded stroke edges where the example showed pixel differences.
- `boolean` takes JSON with exactly `operation` (`union`, `intersection` or `difference`), `left` and `right`. Each operand needs `d` and `fillRule` (`nonzero` or `evenodd`). See `examples/font-vector/boolean-source.json`. PathOps results include the output path, winding rule, area, bounds and input mutation checks. The SVG viewBox follows result bounds. Inspect holes, winding and empty results.

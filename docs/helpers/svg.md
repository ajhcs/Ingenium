# Static SVG to PNG

Use `src/svg/index.js` from the [core helper](capabilities.md). Both functions are async. Choose at most one [renderer selector](renderer-setup.md), `rendererDir` or `sharpModule`.

- `discoverCapabilities({rendererDir?, sharpModule?})` returns `sharp.status`. A successful 2 × 3 SVG-to-PNG probe reports `present` with Sharp and dependency versions. Missing Sharp reports `absent`, while load or probe failures report `errored`.
- `exportSvg({sourcePath, outputPath, rendererDir?, sharpModule?})` preserves the editable SVG and exclusively creates a new `.png`. It returns `{sourceHash, outputHash, width, height, format, renderer: {name, version, versions}}`. Both hashes are SHA-256 of the exact bytes.

Use a regular source file without a symlink at the final component. The output parent must exist. Parent symlinks are resolved to check aliases. Existing outputs, including links, are refused. A failed write can leave a partial file. Inspect it and retry with a fresh name.

## Supported artwork

Use UTF-8 XML with one SVG root, groups, defs, basic geometry, clip paths, text/tspan, titles/descriptions and linear or radial gradients with stops. Use unique IDs. URLs in `fill`, `stroke` and `clip-path` must be literal local references like `url(#ink)` to existing IDs.

- Limits are 2 MiB, 20,000 elements, 64 ancestor levels, 8,192 pixels per side and 16,777,216 pixels total.
- Only enumerated attributes are accepted. Common refusals include `letter-spacing`, `font-style`, `textLength`, CSS, `style`, encoded attribute values, nested roots, `use`, images, links, external resources, scripts, events, animation, filters, masks, DTDs, entity declarations and CDATA.
- For unsupported features, preserve the chosen design. Use another renderer or simplify a separate export copy only where the brief allows. Check the result at size, including host font substitution.

The helper assumes trusted local inputs and stable files. Recognition cannot guarantee native rendering success or bound its memory and duration. Rendering failures propagate and the CLI exits nonzero.

In a checkout, `examples/svg/clipped-orbit.svg` exercises clipping, transforms, an even-odd hole and editable text. Run `node --test tests/svg/*.test.js`. Renderer tests can use `INGENIUM_TEST_SHARP_MODULE` and may skip without Sharp.

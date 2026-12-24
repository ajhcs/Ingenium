# Native UI components

Ingenium authors the markup, behavior and tags. The bundled route uses selected DaisyUI 5.7.50 CSS for 26 recipes. Six Bulma wrappers use a separate local package.

## DaisyUI recipes

```js
import { openResourceLibrary } from './src/resources/index.mjs';
const atoms = await openResourceLibrary({id:'atomic-ui'});
const page = atoms.discover({category:'Forms', query:'choice', limit:4});
const detail = await atoms.inspect({id:'select', theme:'light'});
const source = atoms.select({id:'select'});
const edited = atoms.customize(source, {
  label:'Review stage', description:'Choose a next step.',
  items:['Draft','Review','Ready'], activeIndex:1,
  theme:'dark', size:'large', tone:'primary',
});
await atoms.acquire({selection:edited, outputDir:'/existing-parent/new-select'});
```

`discover` and `search` accept a query up to 128 characters, exact category, up to four tags, offset and limit (1–32, default 12). Use `nextOffset` for paging and `navigate({id})` for related recipes.

| Category | Recipes |
| --- | --- |
| Actions | button, disclosure, dropdown |
| Forms | input, textarea, select, checkbox, radio, toggle, range, file-input, fieldset |
| Feedback | alert, progress, loading, skeleton, status, badge |
| Data | avatar, table, kbd, stat |
| Navigation | breadcrumbs, menu, pagination |
| Layout | divider |

`capabilities()` probes local files. `inspect` verifies selected CSS and the MIT notice. Use only the returned controls. Recipes support subsets of plain label and description, light/dark theme, small/medium/large size and neutral/primary/success/warning/error tone. Some take disabled or checked state, 2–8 distinct items with a zero-based `activeIndex`, or a value of 0–100 (integer for range). Arbitrary HTML, CSS and URLs are unsupported.

`preview({selection})` returns source and evidence in memory. `acquire` writes a new directory with exact `original-N.css` files, local imports, separate authored CSS/JS/HTML, `preview.html`, editable `source.json`, `LICENSE.daisyui.txt` and provenance. Record manual edits separately from the saved selection.

For a supplied package, use `createAtomicUiLibrary({packageDir})` from `src/ui/atomic.mjs` or configure `{"packageDir":"relative/daisyui-package"}` relative to its config file.

```sh
ingenium atomic discover CONFIG.json FILTER.json
ingenium atomic inspect CONFIG.json ID.json
ingenium atomic acquire CONFIG.json SELECTION.json NEW_OUTPUT_DIR
```

Use `{"category":"Forms","limit":4}` for the filter, `{"id":"select","theme":"light"}` for inspection and `{"id":"select","controls":{"label":"Review stage","theme":"dark"}}` for selection.

## Bulma wrappers

Use `createUiLibrary({packageDir})` from `src/ui/index.mjs` with Bulma 1.0.4 for button, input, select, notification, tabs or dialog. Check the package, stylesheet and MIT notice with `capabilities()`. Use `discover({query})`, `inspect({id})`, `select({id})`, `customize(selection,controls)`, `render(selection)` or `acquire({selection,controls?,outputDir})`. Exports retain the entire stylesheet, authored files, preview, source, notice and hashes.

Controls include label, hue 0–359, radius 0–24, small/normal/large size and light/dark theme. Select and tabs take 2–6 options with `activeIndex`. Notification adds a message. Recheck colors after hue edits.

Use the CLI with `{"packageDir":"relative/bulma-package"}`, inspection ID `{"id":"dialog"}` and selection `{"id":"dialog","controls":{"label":"Review choice"}}`.

```sh
ingenium ui discover CONFIG.json dialog
ingenium ui inspect CONFIG.json ID.json
ingenium ui acquire CONFIG.json SELECTION.json NEW_OUTPUT_DIR
```

## In the final composition

Reconcile fixed IDs across instances. After replacing an element, verify action semantics, accessible names, persistent labels, help/error associations, state, handlers and references in the DOM. Exercise the relevant keyboard and focus journey, including clipping, scrolling or forced colors where applicable. See [presentation contexts](presentation-context.md) for theme or direction changes.

DaisyUI demos report filenames without uploading, paginate locally and link breadcrumbs to a fragment. Reduced motion hides the loading mask and stops skeleton animation while retaining status text. Confirm actual product behavior separately.

# Resource routes

For a connector, document fragment, palette, texture, font, icon or web primitive, [search by task](task-resources.md). A lookup can end with the matching entry and its limits. Acquire only what the brief needs. Respect withheld references and exclude full-design and template libraries.

| Need | Guide |
| --- | --- |
| Installed providers, font families or stock links | [Bundled resources](bundled-resources.md) |
| User-local downloads | [Simple Icons](brand-download.md), [Voxel PNGs](local-assets.md) or [selected fonts](font-download.md) |
| Local Fontsource or Iconify packages | [Package sources](package-sources.md) or [paged catalog and Fluent](catalog.md) |
| Retained TTF/WOFF2, Hack or SVGs | [Font packs](font-packs.md) or [SVG packs](svg-packs.md) |
| Shapes, color and surface | [Shapes and palettes](palettes.md#shapes), [CSS materials](materials.md) or [digital textures](textures.md) |
| Small native components | [Atomic UI and Bulma](ui.md) |
| Illustrations or tiles | [Items](items.md) or [source preparation](item-preparation.md) |
| Older remote asset API | [Assets](assets.md) |

Run ES module examples from the [helper root](capabilities.md) with Node 22+. Use existing local inputs and new output directories under existing canonical parents outside the installation. A failed export can leave partial files.

Browse offline in small pages. Separate source labels from inferred name tokens and Ingenium tags. Check the selected item’s actual availability and terms. Preserve original bytes, full available notices, source declarations and edit history alongside derivatives. Inspect the result in its intended context.

## Selected download CLI

Use `brand-download`, `local-assets` or `font-download` for `CLIENT` below.

```sh
node bin/ingenium.mjs CLIENT search CONFIG.json REQUEST.json
node bin/ingenium.mjs CLIENT details CONFIG.json REQUEST.json
node bin/ingenium.mjs CLIENT acquire CONFIG.json REQUEST.json NEW_OUTPUT_DIR
```

Use `{}` offline. Enable `{"allowNetwork":true}` only for an intended download. Search accepts `query`, `offset` and `limit` (1–32). Pass the chosen `id` to details and add `"selected":true` for acquisition. Resolve config paths from the config file and request paths from the caller. Keep fixture results and retained origin claims distinct from live requests. Don’t bypass a denial, bulk-download a collection or silently refetch corrupt files.

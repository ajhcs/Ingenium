# Installed providers

Use `await discoverResources()` from `./src/resources/index.mjs` or `ingenium resources discover` for the installed provider IDs, versions, counts and terms. For individual assets across packs, [search by task](task-resources.md). Discovery reads local metadata. Each selected file still needs its own rights and format checks.

## Local libraries

Open the provider with `await openResourceLibrary({id,...options})`. Its methods depend on the resource.

| Provider ID | Data and route |
| --- | --- |
| `lobe-icons`, `minimal-icons`, `ionicons` | [SVG packs](svg-packs.md) with prepared examples `adobe`, `ic-add`, `add` respectively |
| `remixicon-apache` | SVG pack at 4.6.0 with Apache notice |
| `remixicon-current` | 4.9.1 metadata only under Remix Icon License 1.0. Acquisition refuses. |
| `simple-icons` | Only ActivityPub artwork bundled. [Selected download](brand-download.md) for other originals. |
| `tabler` | Iconify JSON via [catalog](catalog.md). Supply `parserDir` and `iconUtilsDir` for selected conversion. |
| `hack` | Regular and bold WOFF2 [font pack](font-packs.md) with combined notice |
| `atomic-ui` | Native [UI recipes](ui.md) with selected DaisyUI CSS |
| `materials` | Open Props [gradients and noise](materials.md) |

Use an existing saxes installation for SVG inspection. Keep original, prepared and edited files distinct. Fixed fills stay fixed.

```js
import { openResourceLibrary } from './src/resources/index.mjs';
const icons = await openResourceLibrary({id:'ionicons', parserDir:'/existing/parser/npm-directory'});
await icons.search({query:'add', limit:4});
await icons.inspect({id:'add'});
await icons.acquire({id:'add', selected:true,
  customize:{width:96, height:96, color:'#006c70', strokeWidth:16},
  outputDir:'/existing-parent/new-icon'});
```

## Font and stock directories

Use `google-fonts`, `nerd-fonts`, `free-font`, `hack-index` or `awesome-stock-resources`. Each directory and each entry’s files page separately via `offset`, `limit` (1–32) and `nextOffset`. Check font-specific notices. Stock directory CC0 covers the directory alone. Keep held template links excluded.

```js
import { searchResourceDirectory, detailsResourceDirectory } from './src/resources/index.mjs';
const page = await searchResourceDirectory({id:'google-fonts', query:'Abel', limit:4});
const abel = page.entries.find(e => e.id === 'ofl/abel');
if (abel) console.log(await detailsResourceDirectory({
  id:'google-fonts', entryId:abel.id, limit:4,
}));
```

CLI equivalents are `ingenium resources search google-fonts REQUEST.json` with `{"query":"Abel","limit":4}` and `ingenium resources details google-fonts REQUEST.json` with `{"entryId":"ofl/abel","limit":4}`. These commands search directories only.

## User-local files

`await openResourceDownloader({id})` opens an offline client for `simple-icons`, [`voxel-icon`](local-assets.md) (no bundled pixels), or [font downloads](font-download.md). The three font IDs other than `hack-index` open the same client. Filter its pinned selections by repository, e.g. `provider:'google/fonts'`. Directory entries alone lack download pins. Set `allowNetwork:true` only for the intended acquisition.

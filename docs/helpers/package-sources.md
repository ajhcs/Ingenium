# Local Fontsource and Iconify packages

Use `createPackageLibrary` for explicit local packages. For paging, use the [catalog](catalog.md). For prepacked data, use [installed providers](bundled-resources.md).

## Fontsource

Choose a real CSS face by file, Unicode range, weight and style. Indexes vary across packages. Acquisition requires matching OFL-1.1 declarations and the full package `LICENSE`.

```js
import { createPackageLibrary } from './src/assets/packages.mjs';
const library = createPackageLibrary({sources:[
  {id:'inter', kind:'font', packageDir:'/existing/inter/package'},
]});
await library.search({kind:'font', query:'Inter'});
const detail = await library.details({sourceId:'inter', cssFile:'400.css'});
const face = detail.faces.find(f => f.relativeFile === 'files/inter-latin-400-normal.woff2');
if (!face) throw new Error('Inspect the acquired version and actual face list');
await library.acquire({sourceId:'inter', cssFile:detail.cssFile,
  faceIndex:face.faceIndex, selected:true, outputDir:'/existing-parent/new-font'});
```

Keep `font.woff2`, `font.css`, `LICENSE.txt` and provenance together. Style in separate CSS. Verify actual browser font identity and fallback for the chosen text. See [Open Sans and Fraunces coverage](fonts-catalog.md).

## Iconify

Supply `{id,kind:'symbol',packageDir,license:{path,sha256,declaredURL,scope}}`. Match the declared URL and SPDX metadata, hash the complete artwork notice and record any uncertainty about release binding. Library options `parserDir` and `iconUtilsDir` point to an npm directory with saxes 6.0.0 and a trusted executable @iconify/utils 3.1.7 package respectively.

Use `library.acquire({sourceId,name,selected:true,outputDir})` with optional `customize`. Set `width` and `height` within 1–2048. The `color` control (#RRGGBB) replaces existing currentColor and `strokeWidth` (0–16) replaces explicit stroke widths. `customizeSymbol(bytes,controls,{parserDir})` uses the same limits. Preserve resolved, safe and derived SVGs separately. Fixed fills and path data stay intact.

## CLI

```sh
node bin/ingenium.mjs library capabilities library.json
node bin/ingenium.mjs library search library.json font Inter
node bin/ingenium.mjs library details library.json face-query.json
node bin/ingenium.mjs library acquire library.json chosen-face.json ./new-font-export
```

Use `{"sources":[{"id":"inter","kind":"font","packageDir":"local/inter/package"}]}` in `library.json` and `{"sourceId":"inter","cssFile":"400.css"}` in `face-query.json`. Add inspected `faceIndex` and `"selected":true` for `chosen-face.json`. Config paths are config-relative. Request and output paths are caller-relative.

## Optional network acquisition

The library never fetches missing packages. For a selected version, check registry metadata, license and size, then use an existing canonical parent and new directory.

```sh
python3 tools/acquire-npm-package.py @fontsource/inter 5.3.0 ./local/inter
```

Supported families include Fontsource, Fontsource-variable, Iconify JSON, @iconify/utils, Bulma, Open Props and @radix-ui/colors. DaisyUI is excluded. The helper verifies the tarball URL and SHA512 before data-only extraction and retains the archive, metadata and receipt. Signatures remain unverified. Stop on denial, redirect, mismatch or unsafe member.

Limits are 262,144 metadata bytes, 16,000,000 archive or unpacked bytes, 1,000 members and 2,000,000 bytes per member. Only Iconify collection `package/icons.json` allows 5,000,000 bytes.

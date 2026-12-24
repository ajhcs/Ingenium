# User-local Simple Icons

Version 16.35.0 has 3,466 pinned download descriptors and one bundled original, ActivityPub. Browse offline with `search` or `discover` (limit 1–32). Inspect each entry’s aliases, slug, source, license and guidelines.

```js
import { createBrandDownloadClient } from './src/catalog/brand-download.mjs';
const local = createBrandDownloadClient();
await local.search({query:'javascript', limit:4});
await local.details({id:'javascript'});
// Enable the network only for the intended original.
const acquired = await createBrandDownloadClient({allowNetwork:true}).acquire({
  id:'javascript', selected:true, outputDir:'/existing-parent/new-javascript',
});
await local.acquire({id:'javascript', selected:true, reuseDir:acquired.outputDir,
  outputDir:'/existing-parent/new-offline-javascript'});
```

Keep the five acquisition files together for `reuseDir`. It verifies `original.svg`, `LICENSE.md`, `DISCLAIMER.md`, `declaration.json` and `acquisition.json` without refetching. The project CC0 notice matches only explicit CC0 declarations (`projectNoticeMatchesExplicitCC0`). JavaScript declares MIT. Its full individual notice remains missing (`fullPerIconNoticeAcquired:false`). Preserve that distinction and leave trademark permission unresolved.

Live acquisition checks exact size and SHA256 against commit `4d29a35c954699b389a834aacc97dd6e7e74143c`. It rejects redirects, changed URLs, non-200 or encoded responses. Limits are 1,000,000 SVG bytes and `timeoutMs` 10–30,000 (default 15,000). Use new directories under existing canonical parents.

## Optional presentation

Acquisition leaves rendering and XML checks undone. For a size or fill edit, `prepare` verifies the original and uses saxes 6.0.0 for the pinned SVG with one title and one path.

```js
const prepared = await local.prepare({
  id:'javascript', selected:true, sourceDir:acquired.outputDir,
  outputDir:'/existing-parent/new-javascript-presentation',
  parserDir:'/existing/parser/npm-directory',
  controls:{width:128, height:128, fill:'#2468AC'},
});
```

Dimensions are integers 1–2048 (default 64). Fill uses six-digit hex (default black). The derivative drops the root role while preserving viewBox, title and exact path data. This source-specific operation leaves geometry validation and `static-icon-v1` admission untested. [Render](svg.md) `prepared.derivativePath` separately. The extra `derived.svg` and `preparation.json` files make this directory unsuitable for `reuseDir`.

See [selected download CLI](resource-libraries.md#selected-download-cli) for `brand-download`. The additional `prepare` command takes the same arguments as `acquire`, with `sourceDir` and optional `controls` in the request and config-relative `parserDir`.

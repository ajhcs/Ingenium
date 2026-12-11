# User-local Voxel PNGs

The offline index lists 15 native and 15 directed icons at BIAsia/voxel-icon commit `380fbd33513193164b31821ae1ea62b6e9ccd388`. Titles and tokens come from filenames. Pixels are absent until acquisition.

Keep the full `LICENSE.md` with the image. MIT covers the skill code. The custom image terms permit personal and commercial project use and modification. They prohibit selling or redistributing original or modified icon files alone or in packs, libraries, templates or generators. Keep pixels out of redistributed Ingenium bundles.

```js
import { createLocalAssetCatalog } from './src/catalog/local-assets.mjs';
const local = createLocalAssetCatalog();
local.discover({query:'pencil', variant:'native', limit:4});
local.details({id:'pencil'});
// Only for an intended download of this PNG and its full terms.
const selected = await createLocalAssetCatalog({allowNetwork:true}).acquire({
  id:'pencil', selected:true, outputDir:'/existing-parent/new-pencil',
});
await local.acquire({id:'pencil', selected:true, reuseDir:selected.outputDir,
  outputDir:'/existing-parent/new-offline-pencil'});
```

`search` and `discover` accept a query up to 128 characters, variant `native` or `directed`, offset 0–30 and limit 1–32. See the [selected download CLI](resource-libraries.md#selected-download-cli) for `local-assets`.

Acquisition verifies exact size, Git blob identity and terms. Open `preview.html` to decode `original.png`. The helper only checks the header and byte identity. Retain `source.json`, `provenance.json` and the files they describe. `reuseDir` verifies those files offline without refetching.

Use a new output under an existing canonical parent. Requests require HTTP 200 without redirects or automatic retries. Limits are 64 KiB of terms, 2,000,000 PNG bytes, 4096 × 4096 pixels and `timeoutMs` 100–30,000 (default 15,000).

For fixtures, `transport({url,maxBytes,timeoutMs,redirect,signal})` returns `{status,url,body}` with a Uint8Array. Font and brand clients instead expect a Fetch Response.

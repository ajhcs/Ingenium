# Remote asset client

Use this client for Iconify or Fontsource metadata. For local libraries, see [resource routes](resource-libraries.md). The client defaults to offline. Live qualification stopped at HTTP 403 on metadata requests. The issuing layer is unknown. Do not bypass those denials. Offline tests with `injected-fixture` responses establish mechanics only.

## Authorized lookup

Online searches send the query to the provider. Use public terms and enable the network only for an authorized operation. Construction performs no I/O.

```js
import { createAssetClient } from './src/assets/index.mjs';
const client = createAssetClient({
  allowNetwork: true,
  parserDir: '/existing/parser-install',
});
const candidates = await client.search({
  provider: 'iconify', query: 'window', prefix: 'lucide', limit: 8,
});
const choice = { provider: 'iconify', id: 'lucide:window' };
const detail = await client.details(choice);
```

`search` accepts 1–128 characters and a result limit of 1–32 (default 8, Iconify requests 32). Only Iconify accepts `prefix`. `details` returns response hashes, available version, license and supported operations. Check the actual artwork license and attribution before reuse. The provider's software license cannot establish artwork rights.

- [Iconify](https://iconify.design/docs/api/) uses [search](https://iconify.design/docs/api/search.html), [collection info](https://iconify.design/docs/api/collection.html) and one [SVG](https://iconify.design/docs/api/svg.html) at 24 × 24. Selection requires a declared license title, SPDX ID, HTTPS license URL and working parser. The client does not retrieve the license text.
- [Fontsource families](https://fontsource.org/docs/api/fonts) and [details](https://fontsource.org/docs/api/font-id) expose variants without verified file, license and version linkage. Preview and fetch are disabled even with fixture license fields. `validateWoff2(bytes)` checks container bounds only.

For an explicitly selected Iconify result, `await client.preview({...choice, selected:true})` returns validated SVG bytes in memory. `await client.fetch({...choice, selected:true, outputDir})` creates a new directory under an existing parent without symlink ancestors. Render `safe.svg`. Retain untrusted `original.svg` and `provenance.json` with both hashes. Hashes identify observed bytes without authenticating their publisher.

## SVG admission

Check `client.capabilities()` for [saxes 6.0.0](https://github.com/lddubeau/saxes/tree/v6.0.0) (ISC, xmlchars 2.2.0 MIT), resolved locally or from `parserDir/node_modules/saxes`. Nothing installs automatically. The `static-icon-v1` allowlist requires a bounded viewBox and accepts basic geometry, groups, titles and descriptions up to 2,048 elements and 24 levels. It omits comments and rejects unsupported XML, scripting, CSS, external references, visible text, transforms and complex paints. It provides no general SVG sandbox.

## Transport and diagnostics

`limits` may reduce the defaults of 10 seconds including body, 256 KiB metadata, 512 KiB asset and two revalidated same-origin redirects. Requests use fixed HTTPS paths, MIME and stream checks. No automatic retry follows 403 or 429. An injected transport runs as trusted caller code.

Optional `cacheDir` uses a dedicated single-owner directory (32 entries, 8 MiB). Reads verify hashes. Full, locked, corrupt or unexpected contents require inspection. The client neither evicts nor silently refetches.

For a future authorized request, set `captureDiagnostics:true` at construction. `client.diagnostics()` copies the latest eight transport observations in memory, excluding cache hits. Each records timing, mode, endpoint category, stage, outcome and up to three responses with status, MIME category, redirect action and header presence flags. Fingerprints hash this redacted structure only. Neither fingerprints nor transport failures identify the issuing layer. Keep raw errors and provenance separate because they may include URLs and Retry-After values.

Exercise the synthetic icon offline with `node examples/assets/offline-study.mjs NEW_OUTPUT_DIR EXISTING_PARSER_DIR`. The [shadcn MCP docs](https://ui.shadcn.com/docs/mcp) and [registry index](https://ui.shadcn.com/r/registries.json) are metadata references only. This client has no registry installation, unDraw or DiceBear integration.

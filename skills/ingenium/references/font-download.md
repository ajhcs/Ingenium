# Selected font downloads

Browse families in the [directory](bundled-resources.md). The offline downloader searches only pinned selections. Use a repository ID for `provider`.

| ID | Provider and file | Full notices |
| --- | --- | --- |
| `google-abel-regular` | google/fonts, Abel-Regular.ttf | Family OFL and FONTLOG |
| `nerd-hack-regular` | ryanoasis/nerd-fonts, HackNerdFont-Regular.ttf | Hack and Nerd mixed-license notices |
| `free-font-negatape` | jaywcjlove/free-font, NegaTape.ttf | Matching upstream x5y8pxNegaTape OFL and AUTHORS |

```js
import { createFontDownloadClient } from './src/catalog/font-download.mjs';
import { createFontPackLibrary } from './src/catalog/font-packs.mjs';
const offline = createFontDownloadClient();
offline.search({provider:'google/fonts', limit:4});
const detail = offline.details({id:'google-abel-regular'});
// Only for the intended font and its notices.
const selected = await createFontDownloadClient({allowNetwork:true}).acquire({
  id:detail.id, selected:true, outputDir:'/existing-parent/new-abel-source',
});
const local = createFontPackLibrary({manifestPath:selected.manifestPath});
await local.inspect({id:detail.id});
await local.acquire({id:detail.id, selected:true,
  controls:{fontSizePx:40, lineHeight:1.6, letterSpacingEm:0.02},
  outputDir:'/existing-parent/new-abel-preview'});
```

Keep the unmodified font, notices, `manifest.json` and `acquisition.json`. Reopen the [font pack](font-packs.md) offline for typography edits in HTML/CSS. Check browser font identity and fallback for the actual text. The helper never registers fonts. See the [selected download CLI](resource-libraries.md#selected-download-cli) for `font-download`.

## Additional selection

Pass `selection` instead of `id` to `acquire`. Use `details({id})` as a schema example with independently verified values.

- Supply `id`, a listed `provider`, 40-hex `commit`, `version` and a `font` with family, style, weight and format (`truetype` or `woff2`).
- Include 1–32 complete font-specific `notices` with distinct IDs and license labels. For a different repository or commit, document matching font bytes in `noticeBinding`. Repository software terms cannot establish font rights.
- Each file needs its relative `path`, exact `bytes` and `gitBlobSha1` or `sha256`. Caps are 8 MiB TTF, 512 KiB WOFF2 and 64 KiB per notice.

Use a new directory under an existing canonical parent. Immutable GitHub requests reject redirects, changed URLs, non-200 or encoded replies and any size or digest mismatch. `timeoutMs` is 10–60,000 per request (default 30,000). A failed download can leave an incomplete directory. Injected `transport(url,fetchOptions)` returns a Fetch Response and counts as fixture evidence only.

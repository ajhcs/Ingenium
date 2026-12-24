# Page through local packages

`createResourceCatalog({sources,parserDir,iconUtilsDir,fluent})` accepts one to eight [Fontsource or Iconify sources](package-sources.md), a pinned Fluent Emoji Flat package, or both. API paths resolve from the working directory. Use [installed providers](bundled-resources.md) for bundled Tabler.

```js
import { createResourceCatalog } from './src/catalog/index.mjs';
const catalog = createResourceCatalog({
  sources:[{id:'inter',kind:'font',packageDir:'/local/inter/package'}],
  parserDir:'/local/parser/npm-directory',
  fluent:{
    id:'fluent',
    packageDir:'/local/fluent-emoji-flat-package',
    utilsDir:'/local/iconify-utils-package',
    rightsEvidenceFile:'/local/microsoft-LICENSE.txt',
    rightsEvidenceSHA256:'c2cfccb812fe482101a8f04597dfc5a9991a6b2748266c47ac91b6a5aae15383',
    rightsCommit:'1ffb34c752ecf5d402f04cfb4b392c77f57c54bc',
    rightsScope:'Retained Microsoft MIT notice. Exact artwork release binding remains unknown.'
  }
});
const page = await catalog.search({kind:'illustration',offset:3000,limit:32});
const following = page.nextOffset === null ? null
  : await catalog.search({kind:'illustration',offset:page.nextOffset,limit:32});
```

## Offline discovery

`capabilities()` reports local, acquisition-required or error for each source. `search({kind,sourceId,query,offset,limit,filters})` returns `sources`, `total`, `results` and `nextOffset`. All arguments are optional. Results sort by source ID and name. Use `font`, `symbol` or `illustration`, up to 128 query characters, offset 0–100,000 and limit 1–64 (default 24).

- `category` and `sourceTags` use family or collection metadata. `inferredNameTokens` uses hyphen-separated names or the configured font source ID. Each list accepts up to 16 entries, all matched exactly ignoring case.
- `weight`, `style` and `subset` describe advertised fonts. Verify the actual CSS face before use.
- `alias` takes a boolean and `namePrefix` filters names.

Symbol JSON allows 5,000,000 bytes, 20,000 icons and 20,000 aliases. Search caps combined records at 100,000. Fluent 1.2.6 contains 3,174 names and seven aliases despite its declared total of 3,145. Listing an alias leaves its transforms untested.

## What writes files

Font inspection only parses CSS. Pick an actual `faceIndex` from `detail.faces` for acquisition.

```js
const font = await catalog.inspect({sourceId:'inter',cssFile:'400.css'});
const face = font.detail.faces.find(f => f.relativeFile === 'files/inter-latin-400-normal.woff2');
if (!face) throw new Error('Selected Latin face absent');
await catalog.acquire({sourceId:'inter',cssFile:'400.css',faceIndex:face.faceIndex,
  selected:true,outputDir:'/local/new-font-export'});
```

For symbols and illustrations, **inspect writes a preparation directory**. Select one name and supply a new `preparationDir`. Symbols return `previewSVG` after static checks and accept package `customize` controls. [Fluent preparation](item-preparation.md) requires pinned tools and notice evidence. Choose existing palette entries for `recolor` or use the [item background](items.md) control.

```js
const inspected = await catalog.inspect({sourceId:'fluent',name:'avocado',selected:true,
  preparationDir:'/local/new-avocado-inspection'});
await catalog.preview({sourceId:'fluent',name:'avocado',selected:true,
  recolor:{[inspected.detail.palette[0]]:'#7854ab'},outputDir:'/local/new-avocado-export'});
```

**Preview runs acquisition** into a new directory under an existing canonical parent. Keep `catalog-selection.json`, notices and originals. Fluent separates `source/` and `asset/`. Open `previewPath` to inspect rendering. The Latin font sample leaves other scripts and fallback untested.

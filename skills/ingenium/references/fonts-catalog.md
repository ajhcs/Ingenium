# Fontsource static faces

For [local Fontsource packages](package-sources.md), prior offline Chromium checks covered **Latin 400 normal, 700 normal and 400 italic** for each family below. The tested ASCII sentence used one custom font per specimen without fallback. Repeated exports matched the selected WOFF2 hashes.

| Package | Declared metadata |
| --- | --- |
| [Open Sans](https://fontsource.org/fonts/open-sans) `@fontsource/open-sans@5.3.0` | 300–800 by 100, normal and italic, ten subsets |
| [Fraunces](https://fontsource.org/fonts/fraunces) `@fontsource/fraunces@5.3.0` | 100–900 by 100, normal and italic, Latin, Latin-ext and Vietnamese |

For example, select the actual Fraunces Latin file from the inspected CSS.

```js
import { createPackageLibrary } from './src/assets/packages.mjs';
const library = createPackageLibrary({sources:[
  {id:'fraunces',kind:'font',packageDir:'./acquired-fraunces/package'}
]});
const detail = await library.details({sourceId:'fraunces',cssFile:'400.css'});
const latin = detail.faces.find(f => f.relativeFile === 'files/fraunces-latin-400-normal.woff2');
if (!latin) throw new Error('Selected Latin face absent. Inspect source and version.');
await library.acquire({sourceId:'fraunces',cssFile:detail.cssFile,
  faceIndex:latin.faceIndex,selected:true,outputDir:'./selected-fraunces'});
```

Retain the full OFL-1.1 notices with the unchanged fonts. Catalog labels, package versions and binary revisions differ. Variable axes in metadata and other listed faces or scripts fall outside this evidence. Check actual rendered fonts for the intended content, especially when switching weights or languages.

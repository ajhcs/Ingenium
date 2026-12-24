# Layout and delivery checks

Use the [optional helpers](capabilities.md) for the measurements the brief needs. Scope findings to the inputs, profiles and states observed. Automated checks cannot certify accessibility, design acceptance or engineering adequacy.

## Construct a layout

`resolveLayout` in `src/layout/index.mjs` accepts `{version:1, canvas:{width,height}, nodes, tokens?, exceptions?}`. Use a positive canvas at origin (0,0) and up to 1,000 nodes with unique `id` and `op`. Refer to nodes by ID or to `$canvas`. Numeric fields accept `$name` for a numeric token declared as `name`.

| `op` | Node fields | Direct helper |
| --- | --- | --- |
| `box` | `x,y` and `width,height` or `right,bottom`. Conflicting edges fail. | — |
| `inset` | `from,insets` (number or top/right/bottom/left object) | `insetBox` |
| `columns` | `from,count,gutter?` | `columns` |
| `span` | `from,start,span?` (zero-based start into columns) | `spanColumns` |
| `stack` | `from,items,axis?,gap?,align?` (sizes or width/height objects) | `stack` |
| `align` | `from,to,x?,y?` (start/center/end) | `alignBox` |
| `baselines` | `from,step,offset?` | `baselineGrid` |
| `split` | `from,ratio?,axis?,gap?` (golden/equal/positive number) | `ratioSplit` |

The resolver returns `{status,boxes,guides,tokens,exceptions,issues}` without mutating the input. Failed references, cycles or invalid constraints leave independent boxes available. An optical exception `{target,rule:'layout.bounds',kind:'optical',reason}` marks intentional overflow `review-needed`. Measure transforms and glyphs in the render.

## Contrast and reports

`src/checks/index.mjs` provides `relativeLuminance`, `contrastRatio` and this [text contrast check](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).

```js
import { checkTextContrast } from './src/checks/index.mjs';
const issue = checkTextContrast({
  target: '#intro', scope: { profile: 'phone', state: 'default' },
  foreground: '#242249', background: '#f4ead4', fontSizePx: 18, fontWeight: 400
});
```

Use final CSS pixels, numeric weight and opaque sRGB (`#RGB`, `#RRGGBB` or three channels in 0–255). Compare the unrounded ratio against 4.5. The threshold drops to 3 at 24 px, or 18⅔ px for weight 700 and above. For composites, images or gradients, specify a non-solid `composition` to get `review-needed`. An `exception` needs the same scope, a reason and a kind (`inactive`, `decoration`, `incidental-picture`, `logotype`). Confirm applicability before relying on `not-applicable`.

`createIssue` and `createReport` preserve `pass`, `fail`, `review-needed`, `not-run`, `error` and `not-applicable`. An `exact` assessment covers only its named rule. `fingerprintIssue` hashes rule, target and scope, excluding revisions and measurements. Report exceptions need this exact identity, an ID and a reason. The original status remains. Check `diffReports` for introduced, changed and resolved identities alongside changes in sources, environment, scope and exceptions. A missing issue may reflect reduced coverage. `hashIdentity` hashes finite JSON consistently across object key order.

## Inspect a trusted HTML fixture

From a checkout, use new directories under an existing parent. The generator also accepts `--broken` or `--guides`.

```sh
node examples/foundation/build-study.mjs new-fixture
node bin/ingenium.mjs review new-fixture/fixture.json new-evidence --adapter-dir "$adapter" --executable-path "$chromium"
```

Set `adapter` to an existing npm directory with Playwright and `@axe-core/playwright`, and `chromium` to a compatible executable. Explicit adapters resolve only their own dependencies. Keep Chromium's sandbox enabled. Missing dependencies yield `not-run`. Incompatible adapters or launch failures yield `error`. For separate authorized setup or a running local project, see [project tools](https://github.com/ajhcs/Ingenium/blob/main/docs/tools.md).

`reviewFixture` in `src/review/index.mjs` reads the fixture's HTML, optional layout, contrast inputs, report exceptions and 1–8 profiles with 1–4 states each. For direct inspection use `await createBrowserSession({adapterDir,executablePath})` from `src/browser/index.mjs`. If the result has a session, run `await session.inspect({html,profile,state,journeys,screenshotPath})` serially and `await session.close()` in `finally`. The last three fields are optional. Use absolute screenshot paths. Scripts run with external page networking blocked.

- Give each profile a `name` and integer `viewport:{width,height}`. Optional fields include `reducedMotion`, `expectedFonts`, `delivery`, `exceptions` and `textSpacing`. Viewport changes cannot simulate browser zoom. The [text spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html) override tests line height 1.5, paragraph spacing 2em, letter spacing 0.12em and word spacing 0.16em together.
- Give each state a `name` and optional `steps` such as `click`, `focus`, `press` or `waitFor`. Geometry, screenshots and axe cover the state before journeys. Open a dialog in its own state to measure it. Use named journeys with assertions like `expectFocus` for keyboard behavior. Omitted journeys yield `not-run`.
- Review rendered [reflow](../../skills/ingenium/references/responsive-web.md), clipping, masks, glyph fallback and [target-size exceptions](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) in context. Geometry, CSS font availability and [axe results](https://playwright.dev/docs/accessibility-testing) leave visual and behavioral questions open.

Read `summary.json` alongside `report.json`, `raw/`, `views/` and any `layout.json`. Add `--previous FILE` for `delta.json` against an earlier report, or `--renderer-dir DIR` for up to eight Sharp crops of changed problem areas. Exit 0 can include review items, 1 indicates failure or error, and 2 indicates a skipped run or usage problem.

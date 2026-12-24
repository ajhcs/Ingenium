# Changelog

## 0.2.0-alpha.6 — prerelease

The skill now gives models design knowledge and leaves the choices to them.

- Rewrite the main skill around a finish line. No stages or required steps. The brief and any existing design system come first.
- Add pages of usable material: type pairings with settings, twelve complete palettes with measured contrast, layout structures with proportions, chart choices, interface failures and fixes, motion timing, illustration craft, and notes on where each kind of work tends to go flat.
- Name the looks current models fall into when a brief is open, so that using one is a decision.
- Add eight gallery pieces in work the project lacked: an operations screen, a children's reading app, a shop website, a musical instrument, a slide deck, a technical specification, a data story and a bilingual poster. Each explains its choices and when they would be wrong.
- Reduce the skill from 44 references to 12. The helper manuals, study methods and record formats moved to `docs/helpers/`. The helpers themselves are unchanged.

The table of interface failures adapts rows from [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT, notice included). Its habit of saying when not to use something shaped the type, color, layout and chart pages. See the [review](docs/ui-ux-pro-max-review.md).

A small before-and-after test found no measurable improvement in the designs themselves. The review page has the details.

Replace the complete guidance folder and open a fresh session. Links to old files under `skills/ingenium/references/` may need updating to `docs/helpers/`.

## 0.2.0-alpha.5 — prerelease

- Shorten the main skill and all 44 references. Separate guidance for a precise edit, an open comparison and delegated art direction.
- Make responsive layout and motion reviews more specific. Check intermediate frames, distinguish browser zoom from enlarged text and keep failed checks separate from repairs.
- Clarify how to select an exact resource, preserve its notices and verify each exported file. A new bundle test follows links from the main skill to every guide.

Replace the complete guidance folder and open a fresh session. The optional helper interfaces and existing project records are unchanged.

## 0.2.0-alpha.4 — prerelease

- Clarify the guidance for ordinary briefs, delegated art direction, collaborative exploration, and protected edits. Delegated handoffs name a material compromise when the artifact shows one.
- Add Common Measure, an offline interactive percussion score with a readable strike list and editable SVG export.
- Make evaluation cues and reasoning effort configurable. Preserve producer receipts separately from independent judgments and return a failure status when the client run fails.
- Correct the CLI help for selected resource acquisition and show how to choose the exact schematic connector.

The [independent review](docs/behavioral-review.md) records the observed model outputs and their limitations. The uncued runs used one local skill with user configuration ignored. They establish discovery in that setup. The exploration rerun found different typography in the supplied PNG previews and Chromium renders of the editable SVGs.

## 0.2.0-alpha.3 — prerelease

Closes the seven selected CSE live-text handoffs with pinned fonts, complete notices and editable standalone SVG derivatives. Original masters remain byte-identical. Five originals name Arial without a recorded binary; their explicitly authored derivatives use Liberation Sans. Two retain their named DejaVu families. Qualification identifies the derivative scope and binds font bytes and notices, so changed dependencies cannot keep a current qualification.

HTML generation now routes to a portable responsive starter and a concrete inspect/repair/deliver procedure. It covers useful text width, long content, full control labels, keyboard table scrolling, doubled text and actual browser zoom as separate observations. The guidance ZIP includes the original editable starter. Initial failures remain distinct from repaired outputs; selected successful checks do not guarantee every future generated page.

Upgrade notes:

- Replace the selected CSE resource pack alongside the core helper to receive the font-complete handoffs. Existing exported sources are not rewritten. Preserve every accompanying font notice.
- The guidance ZIP now includes `assets/responsive-starter.html`; retain the directory when copying the skill. It remains usable without Node or a renderer.
- Browser-capable real-client evaluation can explicitly select `--sandbox danger-full-access`; the default remains `workspace-write`. This opts out of the client command sandbox for an operator-controlled evaluation and is never selected automatically.
- Open a fresh client session after updating guidance or the global plugin. Actual-client checks [12](https://github.com/ajhcs/Ingenium/issues/12), [13](https://github.com/ajhcs/Ingenium/issues/13) and [14](https://github.com/ajhcs/Ingenium/issues/14) remain open.

## 0.2.0-alpha.2 — prerelease

Repairs release-audit findings in continuation, resource edits, exports and the website. Continuation includes the brief and actual decision values and checks explicitly referenced current sources and outputs. Recipe handoffs retain the selected current state across later edits; unchanged palette acquisition works; task discovery includes bounded texture and icon routes. Document recipes wrap representative long content, and the featured document reflows at narrow widths and enlarged text.

Study bundles include a separate explicit browser export procedure for trusted SVGs that use styles, patterns or filters. The strict SVG helper retains its conservative input boundary. Hosted setup and case studies now include usable instructions and retained source narratives; phone visitors can inspect stage artwork at readable width. Published downloads use versioned artifacts with purpose, size and identity, while source snapshots are labeled separately.

CLI help now describes each command's arguments and outputs. Invalid legacy profiles report the supplied field path; required capabilities distinguish unavailable (exit 2) from a failed probe (exit 1).

Upgrade notes:

- A structurally valid continuation can now exit 1 when a current referenced file is missing or has changed. Read `sourceVerification` and correct or deliberately revise the reference; the command does not rewrite the state or files.
- Keep existing custom recipe files. New handoffs preserve their current generator state; an older handoff is not silently repaired or overwritten by upgrading.
- Guidance and optional helpers update separately. Open a fresh client session after replacing guidance or updating a plugin. See [installation](docs/install.md), [compatibility](docs/compatibility.md), and [remaining limitations](docs/known-issues.md).

## 0.2.0-alpha.1 — prerelease

The candidate adds direct create, compare, revise, review, and continue routes for engineering graphics, documents, and websites. Small tasks can produce editable source with a short continuation note; structured records and durable history remain optional.

It adds verified local project history with conflict detection and explicit recovery, complete declared delivery bundles, task-based resource selection, original document/chart/diagram/illustration recipes, and selected CSE artwork and font resources with retained notices. The site gains individual study-stage routes, usable no-script navigation, editable study downloads, and downloads generated from an actual artifact manifest.

Local inspection adds bounded same-origin multi-route plans, isolated and explicitly connected scenarios, resource-request observations, matched snapshot comparison, cancellation receipts, and readable static reports. Command help, version, and health share the command inventory. Prepared guidance, core helper, inspection companion, selected packs, and studies carry distinct artifact identities; preparing them does not publish them.

Compatibility changes:

- Invalid command usage and explicitly unavailable requested capabilities now return exit 2. Failed operations return 1; cancellation returns 130. Existing imported CLI callbacks still receive objects.
- The additive project envelope is `ingenium-project/1`. Existing records-v1 remains unchanged, and chosen decisions still require an explicit reopen transition. Unknown versions refuse without replacement.
- New inspection snapshots use v2. Existing `inspectProject` and v1 snapshots remain available; mismatched snapshots are not compared as if equivalent.
- Optional helpers require Node 22+. Guidance consumers need no runtime. Browser, rendering, and native font tools remain separate explicit selections.

See [compatibility](docs/compatibility.md) for demonstrated client routes and remaining checks, [release preparation](docs/release-preparation.md) for artifact identity, and [known limitations](docs/known-issues.md). Local tests, model runs, and prepared archives establish only their stated scope.

## 0.1.0 — retained preview

The immutable [v0.1.0 release](https://github.com/ajhcs/Ingenium/releases/tag/v0.1.0) is the earlier preview. Its package has not been replaced or relabeled as this candidate.

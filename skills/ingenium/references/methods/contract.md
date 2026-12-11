# Shared study contract

<!-- Modified review paragraph below adapts Impeccable e3083ac3301e4d10517dd6cb58ab645bc2cb6e1b under Apache-2.0. See ../../LICENSE-IMPECCABLE and ../../NOTICE-IMPECCABLE. Other original guidance remains MIT. -->

Keep the representative content in one editable source. A rename updates linked views without changing subject identity. Layout and styling leave the underlying data intact. For model-backed work, use [connected sketches](../interaction-sketches.md) to check the native bindings and acceptance procedures.

## Structured studies

For `ingenium-method-study/1` records, preserve these distinctions in the source. A quick visual comparison needs no separate report.

- Identify the study by `artifactID`, `revision` and `primaryMethod`. Include purpose, audience, dimensions, layout/appearance/content fidelity, interactivity, specified actions, assumptions, omissions and unresolved choices.
- In `sourceScenario`, distinguish fixture, imported and native sources. Give the available revision, model version, mapping status and backend limits. Use distinct scene, state and view IDs even when multiple views share a `domainID` or `scenarioID`. Map named elements to subjects, requirements or decoration. State the mapping granularity.
- Bind each claim to its subject, evidence, limits, `toolVersion`, `sourceRevision` and `viewRevision`. Separate `specificationStatus` from `result` (`not-checked`, `pass`, `fail`, `blocked` or `N/A`). A static drawing can specify an action without exercising it.

## Stateful edits

Keep the versioned raw draft, valid working revision, selection, editing and focus owners, diagnostics and acknowledged save distinct. Retain invalid input without overwriting valid data. Respect automatic updates where configured. A validation or save response must match the request ID and requested revision and still be current. Local validity alone cannot establish “Saved.”

Resolve an active draft before model undo. Text undo edits the draft. Model undo restores a value as a new revision without inheriting old validation or save results.

## Review

At delivery size, try to identify the current state and next action. Reconcile observations with automated findings, settled choices and source obligations. Prioritize misleading states, lost work, blocked actions and failed recovery. Tie each correction to the affected element and evidence, distinguishing observed problems from predicted effects. Recheck affected views and bindings after edits. For recorded exports, verify source and output hashes separately and refresh stale render evidence.

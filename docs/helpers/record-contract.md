# Creative record contract, version 1

Use an optional JSON record when the task needs durable, scoped decisions. Record a choice only when the user made it. Validation checks structure and references. It cannot establish consent, truth, provenance, artifact existence or design acceptance.

## Exact shape

Use only the fields below. All are required unless marked optional. Strings must contain non-whitespace. IDs match `/^[A-Za-z][A-Za-z0-9._:-]*$/` and are unique across the record and its entries. Each reference array contains distinct IDs of the indicated kind in this record. Arrays may be empty.

| Object | Fields |
| --- | --- |
| Record | `version: 1`, `id: ID`, `revision: nonnegative safe integer`, `purpose: string`, `evidence: Evidence[]`, `interpretations: Interpretation[]`, `decisions: Decision[]`, `artifacts: Artifact[]` |
| Evidence | `id: ID`, `statement: string`, optional `source: string` |
| Interpretation | `id: ID`, `statement: string`, `status: "tentative"`, `evidenceIds: EvidenceID[]` |
| Decision | `id: ID`, `question: string`, `scope: string`, `status: "open" or "chosen"`, `choice: null or string`, `evidenceIds: EvidenceID[]`, `interpretationIds: InterpretationID[]` |
| Artifact | `id: ID`, `description: string`, `evidenceIds: EvidenceID[]`, `decisionIds: DecisionID[]`, optional `path: string` |

An open decision has `choice: null`. A chosen decision has a string choice. Supporting interpretations stay tentative. There are no taste or confidence scores. Keep record and change inputs plain JSON with finite numbers, dense arrays and enumerable data properties only. Cycles, accessors, symbols, extra array fields, class instances and `undefined` are refused.

## Revisions

The [Node helpers](capabilities.md) perform no file I/O and leave inputs unchanged. This example runs from the checkout root on the synthetic poster.

```js
import { readFile } from 'node:fs/promises';
import { validateRecord, reviseRecord } from './src/records/index.mjs';

const record = JSON.parse(await readFile('examples/records/poster.json', 'utf8'));
const { valid, errors } = validateRecord(record);
const next = reviseRecord(record, {
  baseRevision: record.revision,
  updates: { artifacts: [...record.artifacts, {
    id: 'a-proof', description: 'Planned print proof',
    evidenceIds: [], decisionIds: ['d-palette']
  }] }
});
```

`reviseRecord` validates the base and result, then returns a detached record or throws. Its change object accepts exactly these fields.

- `baseRevision` must equal the current revision.
- `updates` replaces at least one whole field among `purpose`, `evidence`, `interpretations`, `decisions` and `artifacts`. Omitted fields persist. Even an equal replacement increments the revision once. Exhausted safe integers are refused.
- Optional `reopen` lists unique declarations with just `decisionId` and a nonblank `reason`, one per affected chosen decision.

Each chosen decision protects its complete object, the record purpose, its referenced evidence and interpretations, and all evidence behind those interpretations. Top-level entry order may change. To change protected content, reopen **every** choice that protects it, including choices sharing that evidence. Retain each ID as open with a null choice in this revision. Only a later revision may record a new explicit choice or remove an unreferenced open decision.

```js
const reopened = reviseRecord(next, {
  baseRevision: next.revision,
  updates: {
    decisions: next.decisions.map(d => d.id === 'd-palette'
      ? { ...d, status: 'open', choice: null }
      : d)
  },
  reopen: [{ decisionId: 'd-palette', reason: 'The user requested another exploration.' }]
});
```

Compare against the latest stored snapshot and manage concurrent writes separately. For an audit trail, retain the prior record and change. The returned record contains no hidden history. Run `node --test tests/records/*.test.mjs` from the checkout root.

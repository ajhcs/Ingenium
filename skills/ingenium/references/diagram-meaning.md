# Choose the diagram by its meaning

When the form is open, follow the reader's question. A table may suffice for a lookup. Preserve established notation, bindings and positions that carry meaning or reflect a settled choice.

| Reader's question | View | Preserve |
| --- | --- | --- |
| What depends on what? | Topology or dependency graph | Relationship types, endpoints, direction, shared dependencies and cycles |
| Who sends what, and when? | Sequence | Participants, messages, ordering and conditions |
| How can one subject change state? | State or lifecycle | Events, guards, legal transitions and distinct outcomes |
| Where does responsibility change hands? | Swimlanes | Owners, activities and handoffs |
| Which service steps can the customer see? | Service blueprint | Customer actions, visible service, backstage work and the visibility boundary |
| When do events or intervals occur? | Timeline | Dates, durations and ordering at the source's precision |

Check meaning against the source. For a simplified view, flag consequential omissions, aggregates and unresolved mappings. A queue's capacity can explain contention. Dropping cancellation can change a lifecycle. Distinguish relationship changes from renames and moves.

At final size, check endpoints, crossings, boundaries and state distinctions without relying on color alone. For formal views follow [engineering conventions](domains.md) and [native source obligations](interaction-sketches.md). A static view cannot demonstrate runtime behavior. For exploratory formats see [design studies](design-methods.md).

This guidance draws on Cathryn Lavery's diagram-design [selection guidance](https://github.com/cathrynlavery/diagram-design/blob/7a12007b5a4246894f342a2e52e78facbc62eca3/skills/diagram-design/SKILL.md), [semantic patterns](https://github.com/cathrynlavery/diagram-design/blob/7a12007b5a4246894f342a2e52e78facbc62eca3/skills/diagram-design/references/semantic-patterns.md) and corresponding type references at that revision. No upstream layout recipe, code, template, font or artwork is included.

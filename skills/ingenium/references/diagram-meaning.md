# Diagrams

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

At final size, follow each line from end to end. Endpoints, crossings, boundaries and states should be clear without relying on color. A crossing alone implies no connection, so mark real junctions.

In a dimensioned drawing, use heavy outlines, medium hidden or secondary edges, and thin dimension and center lines. State the scale and print at it. Put dimensions outside the outline where possible. When a value or rule appears in several places, read them all against each other.

Formal engineering views follow the project's own notation, IDs and source model. Label proposed dimensions, loads and materials as proposed. A drawing can show how something is meant to work, and the responsible engineer decides whether it does.

This guidance draws on Cathryn Lavery's diagram-design [selection guidance](https://github.com/cathrynlavery/diagram-design/blob/7a12007b5a4246894f342a2e52e78facbc62eca3/skills/diagram-design/SKILL.md), [semantic patterns](https://github.com/cathrynlavery/diagram-design/blob/7a12007b5a4246894f342a2e52e78facbc62eca3/skills/diagram-design/references/semantic-patterns.md) and corresponding type references at that revision. No upstream layout recipe, code, template, font or artwork is included.

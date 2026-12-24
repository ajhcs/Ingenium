# Connected wireframes

Use a connected sketch when the behavior of a workflow is still open. Pick a representative path that exposes the uncertainty. Show the relevant workspace, navigation, selection and controls with editable, authorized content. Sketch the outcome and recovery path. Claims about user comprehension need observations of people trying the task. Respect any agreed review point before expanding the study.

When a precedent informs a choice, distinguish what you observed directly from documentation or another reviewer's report. Keep the source, proposed adaptation and limits together. Use [design evidence](design-evidence.md) for reference constraints.

## Follow an action

Show where values come from, what can be entered or selected, defaults, unknowns, preconditions and side effects. Choose controls that fit the data. Precise quantities need units, bounds and resolution. A copied label may lose the identity of a referenced object.

Trace a change through the [editing states](methods/contract.md) that exist in the project. Show validation, refusal and recovery where they affect the path. For example, after a failed save, can the user still find their draft and retry? Show which editor owns it across linked views. Preserve the project's navigation and editing rules. A layout alone cannot justify adding a save gate.

In a working demo, exercise the affected controls and keyboard path. Check focus, linked selection, collapse and return, and resizing where relevant. Tie observations to the starting state, action and actual result. A static drawing specifies behavior and leaves execution untested.

For animated transitions, separate visual progress from action availability, focus and persistence. Check whether the interface changes course, queues new input or ignores it. Test repeated input and reversal midway through the transition, then repeat the task with reduced motion. See [media and delivery](delivery-context.md) for playback checks.

## Check model-backed work in both directions

Use the authoritative model, requirements and acceptance procedures. Keep proposed API changes and unknown semantics distinct from native support.

- Map displayed states and controls by stable IDs or resolvable anchors to their purpose, requirements, properties or commands, types and constraints. Include disabled and modal states. Put annotations alongside the view.
- Trace each required action or state to a UI or justified external route. Check each in-scope requirement for both a realization and an acceptance procedure. Flag missing coverage, including unsupported persistence. Internal fields may need no widget.

Reconcile conflicts with the source. Check visual readability independently from model coverage. Bind results to the exact source revision, view revision and inputs, then recheck affected bindings and views after edits. A trace matrix cannot establish runtime behavior or acceptance. A sketch of a target system grants no authority to operate it.

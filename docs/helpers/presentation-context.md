# Presentation across themes and locales

## Themes

Trace a value from its source through its role to the component, state and region that use it. Two roles may share a color today and diverge in another theme. For unnamed tokens, infer roles from actual elements, states and foreground/background pairs. Keep conflicting evidence visible.

Scope the override to the requested change using the project's inheritance rules. Compare an affected instance with one that should still inherit. Check [rendered pairs and states](checks.md) before claiming contrast. For alternative role mappings see the [palette study](methods/palette-families.md).

## Locales and direction

Preserve canonical values and stable IDs. Apply the project's locale, time zone, precision, unit symbols and missing-value rules to the display. A date without a time must stay a date, and zero must remain distinguishable from unknown. For editable fields, follow the locale's parsing rules and preserve incomplete or invalid drafts under the editing contract.

Inspect long labels, formatted quantities, dates and mixed-direction strings at delivery size. Check reading order and which symbols actually convey direction before mirroring. Open overlays where they render. A web portal outside the originating subtree can lose inherited DOM direction or styles even when framework context survives. Check these separately in the target runtime.

This guidance draws on Ant Design's [theme model](https://github.com/ant-design/ant-design/blob/4e3564d0f3088d0ef96210182732f579c38e5df3/docs/react/customize-theme.en-US.md) and [formatting guidance](https://github.com/ant-design/ant-design/blob/4e3564d0f3088d0ef96210182732f579c38e5df3/docs/spec/data-format.en-US.md), Open Design's [token-role evidence](https://github.com/nexu-io/open-design/blob/8d820a698908dc279ef3d5aeb4ce6d156211a499/plugins/_official/atoms/token-map/SKILL.md), and MUI's [RTL scope](https://github.com/mui/material-ui/blob/2a8f217d7919d80d8760a7b63d6d97a70530deaf/docs/data/material/customization/right-to-left/right-to-left.md). These sources do not establish the effectiveness of this combined workflow. No upstream code, template or asset is included.

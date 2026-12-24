# Optional local capabilities

The standalone skill works without a runtime. Open the HTML examples in `assets/` directly. Commands and imports under `bin/` and `src/` need a checkout or the corresponding [helper package](https://github.com/ajhcs/Ingenium/blob/main/docs/install.md#optional-released-helpers) with Node 22+. Resource packs are separate.

From the core helper root, choose the relevant command. Keep outputs in the project or private workspace, outside the installed package.

```sh
node bin/ingenium.mjs health --probes renderer,resources
node bin/ingenium.mjs check /path/to/record.json
node bin/ingenium.mjs render /path/to/study.svg /path/to/preview.png
```

`health` reports `usable`, `absent`, `error` or `not-selected` per probe. Add `--require renderer` for a nonzero exit if rendering is unavailable. Select an existing [browser adapter](checks.md) with `--probes browser --adapter-dir DIR --executable-path FILE` or [font/vector tools](fonts.md) with `--probes font-vector --python FILE`. Resource discovery covers metadata only.

For [SVG export](svg.md), `capabilities` probes Sharp alone. See [renderer setup](renderer-setup.md) for selectors. Discovery installs nothing and cannot verify client registration or invocation. If a helper is unavailable, use another available tool or continue the editable work and identify any missing deliverable or check.

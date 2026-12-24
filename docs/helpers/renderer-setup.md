# Optional PNG renderer setup

With Node 22+, the [SVG helper](svg.md) resolves Sharp relative to its package by default. A copied plugin may have no dependencies. Select an existing module with `--sharp-module MODULE` or an npm directory with `--renderer-dir DIR`. Use one selector at most. The directory option looks only in that directory's `node_modules/sharp`.

If setup is authorized, install in a separate user-owned location outside the plugin cache. From the chosen working directory in a POSIX shell, run

```sh
renderer="$PWD/ingenium-renderer"
npm install --prefix "$renderer" --save-exact --include=optional --ignore-scripts sharp@0.35.4
```

Set `plugin` to the actual core helper root and `renderer` to the selected npm directory. Probe and export with the same selector.

```sh
node "$plugin/bin/ingenium.mjs" capabilities --renderer-dir "$renderer"
```

Read `sharp.status` even on exit 0. Only `present` confirms a working probe. For a fresh PNG path in an existing directory, run

```sh
node "$plugin/bin/ingenium.mjs" render study.svg preview.png --renderer-dir "$renderer"
```

`absent` means resolution failed to find Sharp. For `errored`, check Node compatibility, platform-specific optional binaries and the [Sharp installation guide](https://sharp.pixelplumbing.com/install/). Keep the lockfile and dependency notices. To restore the dedicated installation after a platform change, use `npm ci --prefix "$renderer" --include=optional --ignore-scripts` and probe again. A failed probe does not authorize system changes.

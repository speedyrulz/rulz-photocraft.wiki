# Development

Start with [`AGENTS.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/AGENTS.md), which has the project rules. This page is the short version.

## Rules that matter most

- **Rust only.** No JavaScript or TypeScript, and no Tauri, Electron or web views.
- **Never crash.** Bad input returns an error. Production code doesn't panic.
- **Everything is a command.** New behavior goes in the engine, so the interface, CLI and MCP all get it.
- **Clean-room.** Work from public specs and observed behavior, never proprietary code or assets.
- **Tests come with every change.**
- **No `unsafe`.** The one exception is the isolated `photocraft-tablet` crate.

## How the code is organized

The crates form layers, and each may depend only on lower ones. `cargo xtask layers` enforces this.

| Layer | Crates | Job |
|---|---|---|
| L0 | `geom`, `cms`, `color`, `raster`, `psd`, `codecs`, `tablet` | Foundations and standalone formats |
| L1 | `doc` | The document model, as pure data |
| L2 | `ops`, `paint`, `algo`, `text`, `vector` | History, brushes, imaging, type and paths |
| L3 | `compose`, `gpu`, `format` | The compositors and `.pcraft` |
| L4 | `io`, `plugins` | File conversion and WebAssembly plug-ins |
| L5 | `engine` | The session and command registry |
| L6 | `ui-egui`, `automation` | The interface and the MCP server |

The apps are in `apps/`: `photocraft` (desktop), `photocraft-cli`, `photocraft-web` and `photocraft-web-boot`. See [`docs/architecture.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/architecture.md).

Some of the design:

- **Two compositors.** The CPU compositor is the reference, and the wgpu compositor puts the canvas on the GPU. They're tested against each other.
- **Copy-on-write tiles.** Sparse tiles keep undo cheap and huge canvases light.
- **Runtime formats.** Bit depth and color model are data, so never assume 8-bit or sRGB.

## Common commands

```sh
cargo run --release -p photocraft   # run the app
cargo test -p <crate>               # test a crate
cargo test --workspace              # test everything
cargo xtask ci                      # the full CI gate
cargo xtask layers                  # check crate layering
cargo xtask wasm                    # check the web build
cargo xtask parity                  # regenerate menu coverage
```

Before you finish a change, run the tests for each crate you touched, then:

```sh
cargo clippy -p <crates> --all-targets -- -D warnings
cargo xtask layers
```

If you added or changed commands, also run:

```sh
cargo test -p photocraft-engine --test panic_hunt -- --ignored
```

[`docs/development.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/development.md) has faster test loops and the rest of the workflow.

## Add a command

1. Put it in the engine, ideally in its own `<area>_cmds` module with a `specs()` function.
2. Give it an id, label, menu path, shortcut, parameter docs, `enabled` and `run`.
3. Use the exact id from `crates/ui-egui/src/menu_catalog.rs`, and the menu item goes live on its own.
4. Add tests, including one that bad parameters return an error and don't crash.

The full checklist is in [`docs/contributing.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/contributing.md).

## Check UI changes by eye

Render offscreen, with no window, and look at the PNG:

```sh
cargo run -p photocraft-ui-egui --example snapshot
```

## Test files

Real-file test sets are fetched into `corpus/`, which is never committed:

```sh
cargo xtask corpus --all    # fetch them
cargo xtask test-corpus     # run the tests
```

## Staying in step with upstream

This repository is a fork. `main` takes in updates from [storytold/photocraft](https://github.com/storytold/photocraft), and a merge can conflict where both sides changed the same lines. The status line at the top of `docs/gaps.md` is the usual place.

## Where things are tracked

| Document | What it covers |
|---|---|
| [`ROADMAP.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/ROADMAP.md) | One-page summary |
| [`docs/gaps.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/gaps.md) | Every known shortfall, ranked |
| [`docs/target-app-parity.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/target-app-parity.md) | The parity assessment against Photoshop |
| [`docs/scorecard.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/scorecard.md) | Measured performance and checklists |
| [`docs/parity-checklist.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/parity-checklist.md) | Menu wiring, generated |

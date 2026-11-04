# Automation

Every menu item, tool and dialog runs a command from one registry. The interface, the command line, the control channel and the MCP server all call those same commands, so scripts and AI agents can do what you can do by hand.

## The command line

The CLI is `photocraft-cli`. Install it from the repository root:

```sh
cargo install --path apps/photocraft-cli --locked
photocraft-cli --help
```

Or run it without installing, using `cargo run -p photocraft-cli --` in place of `photocraft-cli`.

### Common jobs

```sh
# Convert between formats
photocraft-cli convert in.psd out.pcraft

# Print size, mode, depth and the layer tree as JSON
photocraft-cli info out.pcraft

# Run commands on a file, then save
photocraft-cli run in.png \
  --cmd layer.new.layer --params '{"name":"Ink"}' \
  --cmd filter.blur.gaussianBlur --params '{"radius":3}' \
  --out out.psd

# Start from a new blank document
photocraft-cli run --new '{"width":800,"height":600}' --cmd document.inspect

# Apply a list of actions to a folder of images
photocraft-cli batch --actions actions.json --in photos/ --out done/ --format jpg

# Search the command registry
photocraft-cli commands --filter blur
```

Two more subcommands: `droplet` runs a saved droplet against files or folders, and `serve` starts a JSON-lines server on stdio or local TCP. Every subcommand explains itself with `--help`.

### Action lists

`actions.json` holds the steps to run. This form is the easiest to read:

```json
[
  { "command": "filter.blur.gaussianBlur", "params": { "radius": 3 } }
]
```

## MCP, for AI agents

The MCP server lets an AI agent use the app. Register the installed CLI, replacing `/work/project` with a folder the agent may read and write:

```sh
claude mcp add photocraft -- photocraft-cli mcp --automation-read-root /work/project --automation-write-root /work/project
```

Other MCP clients can use this configuration:

```json
{"mcpServers":{"photocraft":{"command":"photocraft-cli","args":["mcp","--automation-read-root","/work/project","--automation-write-root","/work/project"]}}}
```

The tools include `command_list`, `command_run`, `command_batch`, `doc_inspect` and `render_preview`, plus `ui_inspect` and `ui_screenshot` when bridged to the running app. See [`docs/mcp.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/mcp.md).

If the client says it can't find `photocraft-cli`, add Cargo's `bin` folder to the `PATH` the client sees, or use the full path to the program.

## The control channel

The control channel drives the running desktop app over a local, authenticated connection. You can read the interface state, use tools with pointer events, and take offscreen screenshots.

```sh
cargo run --release -p photocraft -- --control 7878 --control-token-file .private/control.token \
  --automation-read-root work --automation-write-root work
```

The automation roots limit which folders it can read and write. The full protocol is in [`docs/control-protocol.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/control-protocol.md).

## Security

Automation can only reach the folders you allow, and some commands are refused entirely because they'd write outside those folders. See the [security model](https://github.com/speedyrulz/rulz-photocraft/blob/main/book/src/automation/security-model.md).

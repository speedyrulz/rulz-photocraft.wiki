# Plug-ins

Plug-ins add new filters. They're small WebAssembly (`.wasm`) files that run in a sandbox, and the same file works on every platform.

Photoshop's own plug-ins (`.8BF`, CEP, UXP) don't work here. Running them would mean executing arbitrary native code, and it couldn't work in the browser build.

## Install from the catalog

1. Open **Plugins › Browse Plugins…**.
2. Search, or scroll through the plug-ins, which are grouped by project.
3. Press **Install** on a row, or tick several and press **Install Selected**.

Downloads run in the background, and you can keep working. Installed filters appear under **Filter › Plug-ins** right away and load again at every start.

**Plugins › Manage Plugins…** shows what you've installed. **Update** appears when the catalog has a newer version than yours, and **Uninstall** deletes the plug-in.

## What's in the catalog

There are 50 plug-ins from six projects:

| Project | Plug-ins | License |
|---|---|---|
| [CHJ85/PhotoCraft-Plugins](https://github.com/CHJ85/PhotoCraft-Plugins) | 33 | MIT |
| [akkk09/artcraft-store](https://github.com/akkk09/artcraft-store) | 12 (no longer maintained, so no updates) | MIT |
| [smyrgeorge/film-lab](https://github.com/smyrgeorge/film-lab) | 2 | MIT |
| [Mitacore/photocraft-plugin-posterize](https://github.com/Mitacore/photocraft-plugin-posterize) | 1 | MIT |
| [shortcircuit486/retouchcraft](https://github.com/shortcircuit486/retouchcraft) | 1 | MIT |
| [emircesur/doom-in-photocraft](https://github.com/emircesur/doom-in-photocraft) | 1 | GPL-2.0 |

The app ships only links and checksums, not the plug-ins. The list is maintained in the [plug-in directory](https://github.com/speedyrulz/photocraft-plugin-directory).

## Is it safe?

Plug-ins are locked down in two ways.

**Checked on download.** The catalog pins each plug-in's address, size and SHA-256 checksum, and addresses must be on GitHub. A download that doesn't match is refused, and so is a plug-in with the wrong id.

**Sandboxed when running.** A plug-in can't reach your files, the network, the clock or anything else outside the image it's given:

| Limit | Default |
|---|---|
| Access to the system | None |
| Plug-in file size | 32 MiB |
| Memory | 512 MiB per instance, 2 GiB per run |
| Running time | 60 seconds per run |

If a plug-in breaks a limit or crashes, you get an error and your document is left untouched.

## Install a plug-in by hand

- **One file:** use **Install Plug-in…** under **Filter › Plug-ins**.
- **A whole folder:** in **Edit › Preferences › Plug-ins**, turn on *Use Additional Plug-ins Folder* and choose *Additional Plug-ins Folder*. Every `.wasm` file directly inside it loads at startup.

If you install a newer version by hand, the catalog won't offer to "update" it back to an older one.

## Add a plug-in to the catalog

Add a listing to the [plug-in directory](https://github.com/speedyrulz/photocraft-plugin-directory), with its address, size and SHA-256. A listing needs a license and the author's own id, and the module must be a standard (ABI v1) plug-in.

## Write your own

Any language that compiles to plain WebAssembly can work, as long as the module has no imports. [`examples/plugins/invert-rs`](https://github.com/speedyrulz/rulz-photocraft/tree/main/examples/plugins/invert-rs) is a complete Rust example, under 1 KiB when built.

```sh
rustup target add wasm32-unknown-unknown
examples/plugins/invert-rs/build.sh
```

The full contract is in [`docs/plugins.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/plugins.md).

## Using plug-ins from automation

All of these work as commands too: `plugin.install`, `plugin.list`, `plugin.run`, `plugin.remove`, and `plugin.store.list`, `.install`, `.uninstall` and `.cancel`.

The control channel and MCP refuse `plugin.store.install` and `plugin.store.uninstall`, because they write to your settings folder. See [Automation](Automation).

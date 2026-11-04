# Troubleshooting

## Find the logs

The app writes a log to a `logs` folder in its settings folder:

| System | Location |
|---|---|
| Windows | `%APPDATA%\Photocraft\logs\` |
| macOS | `~/Library/Application Support/Photocraft/logs/` |
| Linux | `~/.config/photocraft/logs/` |

For more detail, start the app with `RUST_LOG=debug` set.

## Building

### "Application Control policy has blocked this file" (Windows)

The full message ends with `os error 4551`. Smart App Control or a similar policy on Windows 11 is blocking Cargo, Rust or a program made during the build.

- Check **Windows Security › App & browser control › Smart App Control settings**.
- For details, look in **Event Viewer › Applications and Services Logs › Microsoft › Windows › CodeIntegrity › Operational**.

There's no per-app exception, and moving the build folder or reinstalling Rust doesn't fix it. On a managed computer, ask your administrator about an approved development setup. See Microsoft's [Smart App Control FAQ](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions).

### Missing libraries (Linux)

Install the packages listed in [Getting Started](Getting-Started#linux).

### A build error about the Rust version

You need Rust 1.95 or newer. Run `rustup update`.

## Display and graphics

### The window is blank, or graphics glitch

Try a different graphics backend for one launch by setting `WGPU_BACKEND` to `vulkan`, `dx12`, `metal` or `gl`:

```sh
WGPU_BACKEND=vulkan cargo run --release -p photocraft
```

Or draw the canvas on the CPU by setting `PHOTOCRAFT_CPU_CANVAS=1`.

On Linux with several graphics cards, choose one by name with `PHOTOCRAFT_GPU_ADAPTER=nvidia`.

### Dropping files on the window does nothing (Linux, Wayland)

The windowing library doesn't support drag and drop on Wayland yet. You can use **File › Open**, or copy the image in your file manager and paste it with Ctrl+V.

To get drag and drop, start the app under XWayland by setting `WAYLAND_DISPLAY=` to nothing, or set **Preferences › Performance › Linux display server** to X11.

### The interface is blurry (Linux, XWayland)

At a fractional display scale such as 125% or 150%, an XWayland window is enlarged by the desktop, which blurs it. Native Wayland stays sharp.

### The menus are in the wrong language

The app follows your system language. To override it for one launch, set `PHOTOCRAFT_LOCALE`, for example `PHOTOCRAFT_LOCALE=en-US`.

## Plug-ins

### A download fails

The row shows the reason, and **Retry** tries again. A checksum error means the file online no longer matches the catalog, usually because its author rebuilt it. Retrying won't help until the catalog is updated.

### The filter isn't in the menu

Look under **Filter › Plug-ins**, not in the main filter groups. Plug-ins from a folder must be directly inside it, not in a subfolder.

### A filter stops with an error

The plug-in hit a sandbox limit or crashed. Your document isn't changed. Try a smaller image, or report it to the plug-in's author, who's listed in **Plugins › Browse Plugins…**.

## Other documents

The app writes temporary data to scratch disks when memory runs short. See [`docs/scratch-disks.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/scratch-disks.md). For printing, see [`docs/printing.md`](https://github.com/speedyrulz/rulz-photocraft/blob/main/docs/printing.md).

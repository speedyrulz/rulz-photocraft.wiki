# Getting Started

There are no prebuilt downloads of RulZ Photocraft yet, so for now you build it from source. It takes a few commands, and the first build takes a while.

## 1. Install what you need

Every system needs [Rust](https://rustup.rs) 1.95 or newer. Check your version with `rustc --version`.

### Windows

Use the Rust MSVC toolchain, and install Visual Studio or the Microsoft C++ Build Tools with the **Desktop development with C++** workload. Microsoft's [Rust setup guide](https://learn.microsoft.com/en-us/windows/dev-environment/rust/setup) walks through it.

On Windows on ARM, also select **C++ Clang Compiler for Windows**, or make sure `clang-cl.exe` is on your `PATH`.

### macOS

Install Apple's Command Line Tools with `xcode-select --install` if you don't already have them.

### Linux

Install the windowing, graphics and GTK development packages for your distribution:

| Distribution | Command |
|---|---|
| Debian, Ubuntu | `sudo apt install libxkbcommon-dev libwayland-dev libx11-dev libxrandr-dev libxi-dev libgl1-mesa-dev libgtk-3-dev` |
| Fedora, RHEL | `sudo dnf install libxkbcommon-devel wayland-devel libX11-devel libXrandr-devel libXi-devel mesa-libGL-devel gtk3-devel` |
| Arch | `sudo pacman -S libxkbcommon wayland libx11 libxrandr libxi mesa gtk3` |
| openSUSE | `sudo zypper install libxkbcommon-devel wayland-devel libX11-devel libXrandr-devel libXi-devel Mesa-libGL-devel gtk3-devel` |

## 2. Build and run

```sh
git clone https://github.com/speedyrulz/rulz-photocraft
cd rulz-photocraft
cargo run --release -p photocraft
```

To open a file straight away, add its path after `--`:

```sh
cargo run --release -p photocraft -- image.psd
```

Always use `--release` for real work. Image code is slow without it.

## 3. Find your way around

If you know Photoshop, the menus, panels, tools and shortcuts are where you'd expect them. A few places to start:

- **Change the look:** **Window › Theme**. See [Themes](Themes).
- **Add filters:** **Plugins › Browse Plugins…**. See [Plug-ins](Plug-ins).
- **Find a command:** the command palette, ⌘F on a Mac.
- **Change settings:** **Edit › Preferences**.

## Keep it up to date

From the `rulz-photocraft` folder:

```sh
git pull
cargo run --release -p photocraft
```

## Optional: Japanese fonts

Without extra fonts, the app uses your system's Chinese, Japanese and Korean fonts. To build in the Japanese fonts for the interface and the Type tool, get [craft-fonts](https://github.com/storytold/craft-fonts) and point the build at it with an absolute path:

```sh
git clone https://github.com/storytold/craft-fonts ../craft-fonts
CRAFT_FONTS_DIR="$PWD/../craft-fonts" cargo run --release -p photocraft
```

## Optional: run it in a browser

The same app also compiles to WebAssembly. You'll need [Trunk](https://trunkrs.dev):

```sh
rustup target add wasm32-unknown-unknown
cargo install trunk --locked
cd apps/photocraft-web
trunk serve --release
```

Then open http://127.0.0.1:8765. Downloading from the plug-in catalog doesn't work in the browser yet. To host it yourself, see [Docker hosting](https://github.com/speedyrulz/rulz-photocraft/blob/main/packaging/web/README.md#docker).

## Something went wrong?

See [Troubleshooting](Troubleshooting).

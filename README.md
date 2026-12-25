# Zed

This personal fork of [Zed](https://github.com/zed-industries/zed) adds expandable Git history, full-file diffs, PDF and image previews in diffs, and a native PDF viewer. Automatic updates are disabled. Rebuild the fork to update it.

## Build and run

Install the prerequisites for [macOS](docs/src/development/macos.md#dependencies), [Linux](docs/src/development/linux.md#dependencies), or [Windows](docs/src/development/windows.md#dependencies).

```sh
git clone https://github.com/JonasLoos/zed.git
cd zed
cargo run --locked --release
```

On macOS without the Xcode Metal toolchain, use `cargo run --locked --release -p zed --features gpui_platform/runtime_shaders`.

## Licensing

Zed source code is licensed primarily under GPL-3.0-or-later, with Apache-2.0 components where marked.

Run `script/generate-licenses` before bundling to include third-party license notices.

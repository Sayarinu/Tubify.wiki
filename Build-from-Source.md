Tubify is written in Python with PySide6 (Qt Quick and QML). The app's code is in the [`native/`](https://github.com/Sayarinu/Tubify/tree/main/native) folder.

## Run from source

**You need:** Python, plus FFmpeg, Deno and libmpv installed where your system can find them.

```sh
cd native
python -m pip install -e '.[test]'
tubify              # opens with your account
tubify --fixture    # opens with sample data, no account needed
```

## Run the tests

```sh
cd native
python -m pytest tests -q
```

## Project layout

| Folder | Contains |
|---|---|
| `native/src/tubify/` | App code, one folder per feature |
| `native/src/tubify/qml/` | The interface, starting at `Main.qml` |
| `native/tests/` | Unit tests (`test_*`) and smoke tests (`smoke_*`) |
| `packaging/` | Installer definitions for each system |
| `scripts/` | Build, signing and release tools |

## Build an installer

Build each installer on the system it's for. First set the update key:

```sh
export TUBIFY_UPDATE_PUBLIC_KEY="$(gh variable get TUBIFY_UPDATE_PUBLIC_KEY)"
```

| System | You need | Command | Output in `dist/native/` |
|---|---|---|---|
| Linux | pacman, `makepkg` | `./scripts/build-native-linux-package.sh` | `tubify-*.pkg.tar.zst` |
| macOS | Homebrew, uv, Xcode command-line tools | `./scripts/build-native-macos.sh`<br>`./scripts/sign-native-macos.sh <version>` | `Tubify-<version>-macos-arm64.dmg` |
| Windows | uv, MSYS2 UCRT64 (`mpv`, `ffmpeg`), Deno, Inno Setup 6 | `./scripts/build-native-windows.ps1` | `Tubify-<version>-windows-x64-setup.exe` |

On Windows, set the key with `$env:TUBIFY_UPDATE_PUBLIC_KEY = gh variable get TUBIFY_UPDATE_PUBLIC_KEY`. The macOS build refuses uncommitted changes unless you add `--allow-dirty`.

## Rules when changing code

- **New Qt module?** Add it to [`packaging/bundle_contents.py`](https://github.com/Sayarinu/Tubify/blob/main/packaging/bundle_contents.py). The Windows and macOS apps only include the Qt parts listed there, and `test_bundle_contents.py` fails until you add it.
- **New dependency or bundled program?** Add its license to [`THIRD_PARTY_NOTICES.md`](https://github.com/Sayarinu/Tubify/blob/main/native/src/tubify/assets/THIRD_PARTY_NOTICES.md).

**Next:** [Releases](Releases), to get your change merged.

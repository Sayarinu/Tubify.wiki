Most people should [download a release](Installing-Tubify) instead. This page is for people who want to change Tubify or build their own copy.

Tubify is written in Python with Qt Quick (PySide6 and QML). The same code in the [`native/`](https://github.com/Sayarinu/Tubify/tree/main/native) folder runs on Linux, macOS and Windows.

## Run it from the code

```sh
cd native
python -m pip install -e '.[test]'
tubify              # opens with your own account
tubify --fixture    # opens with sample data, no account needed
python -m pytest tests -q
```

To play music, Tubify needs three programs:

- **FFmpeg** and **Deno**, on your `PATH`.
- **libmpv**, installed system-wide or findable by your system. On Linux, that can mean adding its folder to `LD_LIBRARY_PATH`, and on macOS to `DYLD_LIBRARY_PATH`. On Windows, add the folder that holds its DLL to `PATH`.

## Where things are

| Folder | What's in it |
|---|---|
| `native/src/tubify/` | The app. Shared code is at the top. Each feature has its own folder: `account/`, `catalog/`, `playback/`, `lyrics/`, `artwork/`, `downloads/`, `local/`, `integrations/`, `system/` and `updates/`. |
| `native/src/tubify/qml/` | The interface. It starts at `Main.qml`, with the rest in `components/`, `pages/`, `player/`, `settings/`, `dialogs/` and `shell/`. |
| `native/tests/` | Unit tests (`test_*`) and smoke tests (`smoke_*`). |
| `packaging/` | Installer definitions for `linux/`, `macos/` and `windows/`. |
| `scripts/` | Build, signing and release tools. |

## Build an installer

Build each installer on the system it's for.

### Linux

You need an x86_64 system with pacman and `makepkg`.

```sh
./scripts/build-native-linux-package.sh
```

This makes `dist/native/tubify-*.pkg.tar.zst`. The package uses the system's Qt, mpv and FFmpeg, and pacman installs them.

### macOS

You need an Apple Silicon Mac with Homebrew, uv and the Xcode command-line tools.

```sh
./scripts/build-native-macos.sh
./scripts/sign-native-macos.sh <version>
```

The first script makes `dist/native/Tubify-macos-arm64.app`. It installs mpv, FFmpeg and Deno and puts them inside the app, so the app runs without Homebrew. It refuses to build with uncommitted changes; add `--allow-dirty` for a test build. The second script makes `dist/native/Tubify-<version>-macos-arm64.dmg`. Your own builds get a temporary signature that only works on your Mac.

### Windows

You need Windows x64 with uv, MSYS2 UCRT64 (with `mpv` and `ffmpeg`), Deno and Inno Setup 6.

```powershell
$env:TUBIFY_UPDATE_PUBLIC_KEY = gh variable get TUBIFY_UPDATE_PUBLIC_KEY
./scripts/build-native-windows.ps1
```

This makes `dist/native/Tubify-<version>-windows-x64-setup.exe`. It includes Qt, libmpv, FFmpeg and Deno, so people who install it need nothing else.

On Linux and macOS too, set `TUBIFY_UPDATE_PUBLIC_KEY` before building a package, with `export TUBIFY_UPDATE_PUBLIC_KEY="$(gh variable get TUBIFY_UPDATE_PUBLIC_KEY)"`.

## Keeping the Windows and Mac apps small

The Windows and Mac apps include their own copy of Qt. To keep them small, Tubify depends on `PySide6-Essentials` rather than the full `PySide6`, which would add a web browser, 3D and charts. [`packaging/bundle_contents.py`](https://github.com/Sayarinu/Tubify/blob/main/packaging/bundle_contents.py) then keeps only the parts of Qt that Tubify uses. The build fails if the finished app has extra files or grows past its size limit.

If you use a new Qt module in Python or QML, add it to that file. The `native/tests/test_bundle_contents.py` test fails until you do. The Linux package uses the system's Qt, so this doesn't apply to it.

## Licenses

Tubify is under the [MIT License](https://github.com/Sayarinu/Tubify/blob/main/LICENSE). Installers that include other people's software must ship [`THIRD_PARTY_NOTICES.md`](https://github.com/Sayarinu/Tubify/blob/main/native/src/tubify/assets/THIRD_PARTY_NOTICES.md), and every build already does. If you add a dependency or include another program, add it to that file too.

## What the automated checks do

Every pull request builds and tests Tubify on all three systems:

- **Linux:** builds the package, installs it over a stand-in for the old `youtube-music-native` package, and checks the upgrade.
- **macOS:** builds and runs the app, signs it with a throwaway identity on a second machine, and runs the signed app on a third.
- **Windows:** builds, installs, upgrades, opens and uninstalls the app.

The finished installers can be downloaded from the check's page on GitHub. A pull request that only changes documentation skips these builds.

See [Releases and Versions](Releases-and-Versions) for how to open a pull request.

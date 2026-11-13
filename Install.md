Download the file for your system from the **[latest release](https://github.com/Sayarinu/Tubify/releases/latest)**.

| System | Requirements | File |
|---|---|---|
| Windows | Windows 10 or 11, 64-bit | `Tubify-<version>-windows-x64-setup.exe` |
| macOS | macOS 12+, Apple silicon | `Tubify-<version>-macos-arm64.dmg` |
| Linux | 64-bit, with pacman (e.g. Arch) | `Tubify-<version>-linux-x86_64.pkg.tar.zst` |

## Windows

1. Run the setup file. No administrator rights needed.
2. If SmartScreen warns you, choose **More info → Run anyway**.

## macOS

1. Open the `.dmg` and drag **Tubify** into **Applications**.
2. The first time, Control-click Tubify and choose **Open**, then confirm.

## Linux

```sh
sudo pacman -U Tubify-<version>-linux-x86_64.pkg.tar.zst
```

Download only the `.pkg.tar.zst` file, not the `.sig` beside it.

> **Had the old `youtube-music-native` package?** Install the new package with the command above and say yes when pacman asks to remove the old one. Your settings and downloads are kept.

**Next:** [Sign In](Sign-In)

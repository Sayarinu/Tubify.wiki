## Signing in fails

- **Windows:** close Chrome or Edge completely and try again, or sign in with Firefox.
- **macOS with Safari:** give Tubify **Full Disk Access** in **System Settings → Privacy & Security**.

## macOS says Tubify can't be opened

Control-click Tubify, choose **Open**, then confirm. Or go to **System Settings → Privacy & Security** and choose **Open Anyway**.

## Windows SmartScreen blocks the installer

Choose **More info → Run anyway**.

## pacman says the package is corrupted

Delete the `.pkg.tar.zst.sig` file from the same folder and try again.

## The update from the old Linux package doesn't install

Packages from before 1.0 were called `youtube-music-native` and can't update themselves to Tubify. Install the newest package once by hand. See [Install](Install#linux).

## An old version won't update

Versions released before November 2026 can't check new updates. Download and install the [latest release](https://github.com/Sayarinu/Tubify/releases/latest) once. Your settings and downloads are kept.

## Something else

1. In Tubify, go to **Settings → Troubleshooting** and save a diagnostics report. It leaves out private details.
2. [Open an issue](https://github.com/Sayarinu/Tubify/issues) and attach the report.

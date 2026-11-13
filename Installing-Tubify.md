Download the newest version from the [Releases page](https://github.com/Sayarinu/Tubify/releases/latest). Choose the file for your system:

| System | File | You need |
|---|---|---|
| Windows | `Tubify-<version>-windows-x64-setup.exe` | Windows 10 or 11, 64-bit |
| macOS | `Tubify-<version>-macos-arm64.dmg` | macOS 12 or later, on Apple silicon (M1 or newer) |
| Linux | `Tubify-<version>-linux-x86_64.pkg.tar.zst` | 64-bit Linux that uses pacman, such as Arch |

## Windows

1. Run the setup file. It installs Tubify for your account only, without administrator rights, and adds it to the Start menu. You don't need to install anything else.
2. Windows SmartScreen may warn about an unrecognized app, because Tubify isn't signed with a paid Microsoft certificate. Choose **More info → Run anyway**.

## macOS

1. Open the `.dmg` file and drag **Tubify** into **Applications**.
2. Tubify isn't notarized by Apple yet, so macOS warns the first time you open it. Control-click the app, choose **Open**, then confirm. Or open it from **System Settings → Privacy & Security → Open Anyway**.

## Linux

Download only the `.pkg.tar.zst` file, then install it:

```sh
sudo pacman -U Tubify-<version>-linux-x86_64.pkg.tar.zst
```

pacman installs everything Tubify needs.

If pacman says the package is corrupted, check for a `.pkg.tar.zst.sig` file from the release in the same folder. pacman reads it as a GPG signature, which it isn't. Delete that file and try again.

**Updates:** if your account is an administrator (in the `wheel` group) and you're signed in at the computer, updates install without a password. Tubify first checks that each update is a newer release signed with its release key. Other accounts are asked for an administrator password. The first update from a version without this feature asks for your password one last time.

### Upgrading from before 1.0

Before version 1.0, the package was called `youtube-music-native`. Its built-in updater only accepts that name, so the in-app update can't install the renamed package. Download the new package and install it once by hand:

```sh
sudo pacman -U Tubify-<version>-linux-x86_64.pkg.tar.zst
```

Answer yes when pacman asks to remove `youtube-music-native`. Your settings, downloads and sign-in are kept: Tubify moves its folders to their new names the first time it opens. After that, updates install from inside the app again.

## Signing in

1. Sign in to [YouTube Music](https://music.youtube.com) in the browser you normally use. Firefox, Chrome, Edge, Safari and others work.
2. Open Tubify and choose **Sign in via Browser**. Tubify reuses that sign-in, so you never type your password into Tubify. It keeps the sign-in in your system's secure storage: Windows Credential Manager, the macOS Keychain or your Linux keyring.
3. Start listening. The player bar opens the queue and lyrics, and its arrow opens the full-screen player.

Tips for each system:

- **Windows:** Chrome and Edge lock their sign-in data while they're running. If signing in fails, close the browser and try again, or sign in with Firefox.
- **macOS:** Tubify uses your default browser, and opens it if it's closed. Chrome-based browsers ask once for Keychain access. Safari needs **Full Disk Access** for Tubify. When macOS asks whether Tubify may use the Keychain, **Always Allow** keeps working after updates.

## System controls

- **Windows:** song details show in the media flyout, and the media keys work, including play/pause, next, previous and seeking.
- **macOS:** Tubify appears in Now Playing and responds to the media keys. It also opens `ytmusic-native://` links.
- **Linux:** Tubify adds itself to your app menu, and desktops that support MPRIS show its playback controls.

## Coming from an older download

Tubify moved to this repository with new signing keys in November 2026, and the older releases were removed. Builds from before the move can't check newer updates, so install the newest release by hand once. Your settings and downloads are kept.

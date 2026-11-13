Releases are signed so that installed apps can trust their updates. This page explains the keys, who can use them, and what to do if one leaks.

## The keys

Three secrets sign releases:

- `TUBIFY_SPARKLE_PRIVATE_KEY` signs Mac updates, the Linux package and the Windows installer. It's an Ed25519 key.
- `TUBIFY_MACOS_SIGNING_P12` and `TUBIFY_MACOS_SIGNING_PASSWORD` sign the Mac app.

They're kept only in the protected `release` environment on GitHub, which `scripts/setup-release-protection.sh` sets up. Releases fail without them. Keep a secure backup of the Sparkle key before you replace or delete it: installed apps trust the matching public key built into them.

Two public values are GitHub variables, so builds read them when they run:

- `TUBIFY_UPDATE_PUBLIC_KEY`: the key that apps and the Linux update helper trust. A release fails if it doesn't match the Sparkle key.
- `TUBIFY_MACOS_SIGNING_CERT`: the Mac certificate's SHA-1 fingerprint. A release fails if the app was signed by anything else.

These variables aren't secret, but they change without a PR or any git history. Treat changing `TUBIFY_UPDATE_PUBLIC_KEY` like changing the key itself.

## How each system checks updates

- **macOS:** Sparkle checks each update's signature. The app is signed with a stable self-signed identity, so Keychain approvals survive updates. It isn't notarized by Apple, so macOS warns the first time it opens.
- **Linux:** the package's `apply-update` helper installs an update without a password only when its signature checks out and it's newer than what's installed, or is a stable release replacing an experimental build and no older than the version in the package's `oldest-switch-version` file. CI writes the newest stable release into that file, which limits how far a program on the computer can roll Tubify back. A package without that file never switches back without a password.
- **Windows:** the installer has no Authenticode signature, so SmartScreen warns the first time it opens. Fixing that, and the Mac warning, needs paid certificates from Microsoft and Apple.

On Linux, pacman reads `.sig` files as GPG signatures, so the app looks for `.ed25519` first. The same signature is also published as `.sig` for 0.8.1 installs, which only look for that name, until none remain.

### Signing a Mac update

`native/sign_update.py` takes the 32-byte seed that Sparkle's `sign_update --ed-key-file -` expects out of the stored 64-byte key. It passes the seed only on standard input, and checks the signature before using it. Sparkle's own tool is tested against RFC 8032 before packaging. These signatures don't replace Apple notarization.

## Who can reach the keys

- **Only release runs.** Only runs on `main` or `experimental` can use the keys, and those runs publish automatically. A branch that changes a workflow can't reach them.
- **Only people who can merge.** Changes reach those branches only through PRs, and only people with write access can merge. Today that's just the owner. Contributors work from forks, so the owner's merge is their approval. Giving someone write access lets them publish a signed release.
- **Only the signing job.** The `sign` job runs on a fresh machine, installs only one hash-pinned dependency, and never runs anything the build jobs made. A separate `macos-verify` job, with no keys, runs the signed app. `native/tests/test_release_security.py` fails if any of this stops being true.
- **Other protection.** Third-party actions are pinned to exact commits, release branches and tags can't be force-pushed or deleted, and GitHub secret scanning blocks pushes that contain known secret formats.

### What this can't stop

- Someone with the owner's GitHub account can change all of this. Protect it with two-factor authentication.
- Malicious code that reaches a release branch still gets signed. That's why every change goes through a PR.

## The November 2026 move

Tubify moved to this repository with new signing keys in November 2026, and earlier releases were removed. Builds from before the move can't verify newer updates, so their users need to install once by hand.

## If a key leaks

Replacing a key isn't enough on its own: Macs that approved the old certificate keep trusting it.

### The Mac signing identity

1. Run `scripts/setup-release-protection.sh --new-identity`.
2. On each Mac, sign out of Tubify, which deletes the saved session. Sign in again, and remove and re-add any saved Last.fm and Better Lyrics credentials.
3. Revoke your Google sessions and change your Last.fm credentials.

### The Sparkle key

This is urgent: it signs updates, Windows runs what it signs, and Linux packages install as root without a password.

1. Generate a new key.
2. Replace the secret and the public key variable with `scripts/setup-release-protection.sh --sparkle-key-file FILE`.
3. Publish a release. Installed apps still trust the old key, so they can't verify it. Tell people to install it by hand.

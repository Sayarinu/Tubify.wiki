Releases are signed so installed apps can trust their updates.

## Secrets

Stored only in the protected `release` environment on GitHub. Set them up with `scripts/setup-release-protection.sh`.

| Secret | Signs |
|---|---|
| `TUBIFY_SPARKLE_PRIVATE_KEY` | macOS updates, the Linux package and the Windows installer |
| `TUBIFY_MACOS_SIGNING_P12` and `TUBIFY_MACOS_SIGNING_PASSWORD` | The macOS app |

**Back up the Sparkle key.** Installed apps only trust updates signed with it.

## Variables

Public values, stored as GitHub variables:

| Variable | Holds |
|---|---|
| `TUBIFY_UPDATE_PUBLIC_KEY` | The public key apps trust. Must match the Sparkle key. |
| `TUBIFY_MACOS_SIGNING_CERT` | The macOS certificate's SHA-1 fingerprint |

Changing a variable leaves no git history. Treat changing `TUBIFY_UPDATE_PUBLIC_KEY` like changing the key itself.

## Who can use the keys

- Only release runs on `main` or `experimental`, and only in the `sign` job.
- Only people with write access can merge, which today is just the owner.
- `native/tests/test_release_security.py` fails if these protections are weakened.

Protect the owner's GitHub account with two-factor authentication. Anyone with it can change all of this.

## Why apps show warnings

| System | Warning | Fix (not done) |
|---|---|---|
| macOS | "Can't be opened" on first launch | Paid Apple Developer ID |
| Windows | SmartScreen | Authenticode certificate |

## If a key leaks

### macOS signing identity

1. Run `scripts/setup-release-protection.sh --new-identity`.
2. On each Mac, sign out of Tubify and sign in again. Remove and re-add Last.fm and Better Lyrics credentials.
3. Revoke your Google sessions and change your Last.fm password.

### Sparkle key (urgent)

This key signs updates that Windows runs and Linux installs as root.

1. Generate a new key.
2. Run `scripts/setup-release-protection.sh --sparkle-key-file FILE`.
3. Publish a release, then tell users to install it by hand. Installed apps still trust the old key.

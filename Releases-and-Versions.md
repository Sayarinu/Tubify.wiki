Every merge into `experimental` or `main` publishes a release automatically. There is no manual approval step, so the pull request checks are the last chance to stop a change.

## Two channels

| Branch | Publishes | Version | Tag | In the app |
|---|---|---|---|---|
| `experimental` | a GitHub prerelease, never marked Latest | `X.Y.ZbN` | `Tubify-Experimental-X.Y.ZbN` | Experimental |
| `main` | a full release | `X.Y.Z` | `Tubify-X.Y.Z` | Stable |

Apps and release titles show these as "Tubify 0.7.1" and "Tubify Experimental 0.7.1b2". See [Updates and Channels](Updates-and-Channels) for what users see.

## From change to release

1. **Make a ticket branch.** Branch from `experimental`, named after the LUNE ticket, for example `LUNE-635`.
2. **Open the PR with `scripts/open-prs.py`.** It takes the PR title from the branch's first commit subject and the description from that commit's body, then waits for the checks and fails if any do.
   - `scripts/open-prs.py`: this branch into `experimental`.
   - `scripts/open-prs.py LUNE-1 LUNE-2 LUNE-3`: a GitHub stack of PRs, bottom first.
   - `scripts/open-prs.py --into stable`: the release PR from `experimental` into `main`.
   - `scripts/open-prs.py --into stable LUNE-1`: an urgent fix straight into `main`.
3. **Squash-merge** ticket PRs into `experimental`. Each merge ships an experimental build.
4. **Release** by merging the `experimental` → `main` PR with a **merge commit**, never squash or rebase, so both branches keep the same history. That publishes the stable release.
5. After an urgent fix to `main`, merge `main` back into `experimental`.

### The PR checks

- **PR policy** checks the branch name, title, target branch and that commits use a GitHub noreply email. For PRs from forks, it checks only the target branch.
- **Release size** shows which version bump the PR will cause. It warns, but doesn't block, when a title sounds like a feature and has no **Feature** label.
- **Tubify checks** build and test all three systems. See [Building from Source](Building-from-Source#what-the-automated-checks-do).

The release branches require "Branch, title and base" and "Tubify checks passed", so a PR with a failing check can't merge.

## Version numbers

Each release adds to the newest stable version, by the largest label among the PRs merged since:

| Label on a merged PR | Bump | Example |
|---|---|---|
| none (the default) | small change | 0.1.1 → 0.1.2 |
| **Feature** | new feature | 0.1.7 → 0.2.0 |
| **Major Release** | major release | 0.4.2 → 1.0.0 |

An experimental build is numbered after the stable version it's leading up to, plus a build count. `0.7.1b1`, `0.7.1b2` and so on come before `0.7.1`, so an experimental user is updated to the stable release automatically.

To jump to a particular version, raise it in both `native/pyproject.toml` and `packaging/linux/PKGBUILD`. A higher version written there wins over the calculated one. Pushing a tag yourself doesn't build anything; only merges into `main` or `experimental` do.

## What a release contains

After every build and test passes, the release gets:

- The Windows, macOS and Linux installers.
- `SHA256SUMS`, to check the downloads.
- `appcast.xml`, which tells Mac apps about the update.
- The Linux package's signature, as `.ed25519` and, for 0.8.1 installs, also as `.sig`.
- Short notes made from the merged PR titles: **New** for Feature and Major Release PRs, and **Improvements and fixes** for the rest, then a download table. Experimental notes list changes since the previous experimental build. The in-app update window shows only the changes.

Published releases are never overwritten. Releases include only the app installers; the source package is built only to test upgrades.

### How the release is built

- A `version` job works out the version. `scripts/native-release-version.py` writes it into `native/pyproject.toml` and the PKGBUILD in a local commit that's never pushed, so every installer is built as that version.
- Runs on `main` and `experimental` take turns, so each one counts from the version the previous one published.
- `scripts/native-release-notes.py` writes the notes.
- The Linux package is named `tubify`. Before 1.0 it was `youtube-music-native`, which it replaces.

### Linux performance check

`native/release_gate.py` checks the saved Linux performance results in `native/evidence/linux-performance.json` against fixed targets for scrolling, input, startup, local audio, streaming, memory, idle CPU and a 30-minute soak test. It doesn't measure anything itself: it only rejects results that are missing or miss a target. CI runs it when the Linux workflow runs on a tag. Update the results when a change could affect these numbers.

## Dependencies

Releases are signed and published automatically, so what they're built from is pinned:

- **Python packages** are locked by hash in `native/uv.lock`. Only the build tool in `packaging/build-constraints.txt` is pinned by version alone, and it isn't shipped in the app.
- **The Linux build** uses an Arch container image pinned by digest, with packages from a dated [Arch archive](https://archive.archlinux.org/) snapshot. Update both together in `.github/workflows/native-linux-build.yml`.
- **Deno** is pinned to an exact version, and third-party GitHub Actions to exact commits.
- **Sparkle**, the Mac updater, is pinned to 2.10.1 and checked against its SHA-256.

Not pinned yet: the mpv and FFmpeg from Homebrew and MSYS2 for the Mac and Windows builds, and Inno Setup from Chocolatey. None of them makes pinning simple. The Linux package also takes its Python packages from Arch when someone installs it, so `uv.lock` doesn't cover that.

Dependabot opens weekly PRs to update `uv.lock` into `experimental`, and security fixes into `main`. To update yt-dlp sooner, for example when a YouTube change breaks playback:

```sh
uv lock --project native --upgrade-package yt-dlp
```

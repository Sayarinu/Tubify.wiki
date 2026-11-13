Every merge into `experimental` or `main` publishes a signed release automatically. There's no manual approval, so a change must pass its checks before it merges.

## Channels

| Branch | Publishes | Example version |
|---|---|---|
| `experimental` | A prerelease on every merge | Tubify Experimental 1.2.0b3 |
| `main` | A full release on every merge | Tubify 1.2.0 |

## Making a change

1. Create a branch from `experimental`, named after the ticket, for example `LUNE-635`.
2. Commit. The first commit's subject becomes the PR title and its body the PR description.
3. Open the PR with `scripts/open-prs.py`. It waits for the checks.
4. Squash-merge into `experimental`.

| Command | Opens |
|---|---|
| `scripts/open-prs.py` | This branch into `experimental` |
| `scripts/open-prs.py LUNE-1 LUNE-2` | A stack of PRs, bottom first |
| `scripts/open-prs.py --into stable` | The release PR, `experimental` into `main` |
| `scripts/open-prs.py --into stable LUNE-1` | An urgent fix into `main` |

## Releasing to Stable

1. Run `scripts/open-prs.py --into stable`.
2. Merge with a **merge commit**. Never squash or rebase, so both branches keep the same history.

After an urgent fix to `main`, merge `main` back into `experimental`.

## Version numbers

Add a label to the PR to choose the version bump:

| Label | Bump | Example |
|---|---|---|
| none | Patch | 1.1.0 → 1.1.1 |
| **Feature** | Minor | 1.1.3 → 1.2.0 |
| **Major Release** | Major | 1.4.2 → 2.0.0 |

The **Release size** check on each PR shows the bump it will cause.

To force a version, raise it in both `native/pyproject.toml` and `packaging/linux/PKGBUILD`.

## PR checks

| Check | Verifies |
|---|---|
| Branch, title and base | Branch name, PR title, target branch and noreply commit emails |
| Release size | The version bump (warning only) |
| Tubify checks passed | Builds and tests on Windows, macOS and Linux |

PRs that only change documentation skip the builds.

## Dependencies

- Python packages are locked in `native/uv.lock`. Dependabot opens update PRs weekly.
- To update yt-dlp right away, for example when YouTube breaks playback:

  ```sh
  uv lock --project native --upgrade-package yt-dlp
  ```

- The Linux build's Arch image and package snapshot are pinned in `.github/workflows/native-linux-build.yml`. Update both together.

## Linux performance evidence

`native/release_gate.py` checks `native/evidence/linux-performance.json` against fixed targets for scrolling, startup, playback, memory and CPU. Update that file when a change could affect performance.

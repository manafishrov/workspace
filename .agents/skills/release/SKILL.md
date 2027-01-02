---
name: release
description: Release the Manafish app, ROV firmware, MCU firmware, ESC firmware or Wi-Fi bridge, as a release candidate or a stable version. Use when asked to cut, tag, publish or promote a release or RC.
---

# Release

Pushing a `vX.Y.Z` or `vX.Y.Z-rc.N` tag makes a repository's CI build a draft
GitHub release. Publishing the draft ships it.

Stop for the user's approval at most three times:

1. The whole plan, which covers every commit and tag in it.
2. Publishing `mcu-firmware` and `esc-firmware`.
3. Publishing `firmware` and `app`.

Skip a stop that has nothing to publish. `wifi-bridge` joins the first publishing
stop, or gets its own if released alone. If the plan changes, ask again.

## Order

1. `mcu-firmware` and `esc-firmware`
2. `firmware`, which bundles both and downloads them from their **published**
   releases
3. `app`

Release only what changed, and skip the rest. `wifi-bridge` can go at any time.
`ui` releases itself when pushed to `main`, so never tag it.

## 1. Plan

In each repository, fetch `origin` with tags, then list what is new on `main`
since the last release and check that CI passed on its latest commit.

- **RC:** the next `-rc.N` for the version, starting at `rc.1`. Pick the version
  with SemVer from the changes since the last stable release.
- **Stable:** promotes the last RC. Ask for the `TESTING.md` results if you don't
  have them. Renovate merges to `main` on its own, so also show everything that
  landed after the RC. If any of it affects what ships, recommend a new RC.
  A stable `firmware` must bundle stable MCU and ESC firmware.

Write the release notes: a few plain sentences for ROV users about what changed
for them, which versions to use together, what the firmware bundles, and
anything not tested on hardware. Match the repository's recent releases. Google
Play cuts the app's notes at 500 characters.

Show the user the versions, the changes and the notes for every repository in
one plan, and **wait for approval**.

## 2. Tag

Start a branch from the latest `origin/main` and set the version:

| Repository | Files |
| --- | --- |
| `mcu-firmware` | `src/version.h`: the three numbers, and the fallback string with any `-rc.N` |
| `esc-firmware` | `VERSION`: `X.Y.Z`, never with `-rc.N` |
| `firmware` | `pyproject.toml`, then `nix shell nixpkgs#uv -c uv lock`. For new MCU or ESC firmware, update the URLs in `flake.nix`, then run `nix flake lock` |
| `app` | `src-tauri/tauri.conf.json`, `Cargo.toml`, the `manafish` package in `Cargo.lock`, and a new first `<release>` in the metainfo XML (RCs have `type="development"`). Stable also needs an entry in `src/compatibility.json`, see below |
| `wifi-bridge` | None |

For the app, run `python3 scripts/validate-release-version.py vX.Y.Z`. Run the
quality gates in the repository's `AGENTS.md`, if it has one. Then commit, tag
and push:

```sh
git commit -am "chore(release): vX.Y.Z"   # skip if no file changed
git tag -m vX.Y.Z vX.Y.Z
git push --atomic origin HEAD:main vX.Y.Z
```

If `main` moved and the push is rejected, go back to the plan. Never force-push,
and never move or reuse a pushed tag. Fix a bad release with a new version.

### App and firmware compatibility

`src/compatibility.json` in `app` maps each stable app version to the stable
firmware versions it was tested with, such as `"1.2.1": ["1.3.1"]`. The app warns
about pairs that are not listed. Never add RCs, and only add pairs the user
confirms were tested together.

- **Stable app:** add the new version with its firmware versions in the release
  commit.
- **Stable firmware without a new app:** add the firmware version to each app
  version that works with it, and push that to `app`'s `main` as
  `feat: mark app X.Y.Z compatible with firmware X.Y.Z`. Installed apps read the
  file from `main`, so this needs no app release.

Include the new pairs in the plan the user approves.

## 3. Publish

Wait for the Release Build to pass. The firmware takes about two hours and the
app about 25 minutes. Then put the approved notes in the draft:

- `firmware`: keep the `<!-- assets:start -->` to `<!-- assets:end -->` block
  exactly as it is, below the notes. The app relies on it.
- `wifi-bridge`: keep the README link, below the notes.
- Others: replace the generated notes.

Check that each draft has its files and the right prerelease flag. When all the
drafts for this stop are ready, give the user the links and **wait for
approval** to publish them together. For a stable app, say that publishing also
sends it to Google Play production and App Review.

```sh
gh release edit vX.Y.Z -R manafishrov/<repository> --draft=false
```

Publish `firmware` before `app`. After publishing the app, check that Release
Distribution passes.

Finish with a link to each release and anything left to do. For an RC, that is
running `TESTING.md`.

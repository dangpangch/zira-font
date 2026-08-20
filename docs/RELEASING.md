# Releasing

How to modify the fonts and publish a new version.

[中文版](RELEASING.zh-CN.md)

## 1. Modify the fonts

Edit `private-build-plans.toml` (variants, weights, slopes, etc.), then commit and push:

```bash
git add private-build-plans.toml
git commit -m "feat: adjust Zira Sans variants"
git push
```

## 2. Release a new version

```bash
./release.sh 0.0.2   # bump the version; release.sh refuses to reuse an existing tag
```

## 3. What happens automatically

`./release.sh` pushes a `v*` tag, then two workflows run in sequence:

1. **Release Zira Fonts** (`build-fonts.yml`)
   - Checks whether `private-build-plans.toml` changed since the last release tag — if not, the build is skipped.
   - Builds the fonts (TTF + WOFF2), creates a GitHub Release `v0.0.2` with `zira-ttf.zip` / `zira-woff2.zip` (including the per-family CSS).
2. **Publish to npm** (`publish-npm.yml`)
   - Triggered automatically when the release succeeds; verifies the tagged Release exists (skips if the build was skipped).
   - Downloads `zira-woff2.zip` and publishes `zira-font@0.0.2` (npm trusted publishing / OIDC preferred, `NPM_TOKEN` as bootstrap fallback).

## Web projects

- **`@latest` URL** — updates automatically, nothing to do:

  ```html
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/zira-font@latest/zira/fonts.css">
  ```

- **Pinned version URL** (e.g. `@0.0.1`) — bump the URL to the new version, or use a semver range (`@0`, `@0.0`) to get updates automatically.

## Notes

- If only the build system changed (workflows/scripts) and not the font design, no release is needed; even if a tag is pushed, the build is skipped when `private-build-plans.toml` is unchanged.
- To build against a different Iosevka version, manually run **Release Zira Fonts** with a `version` and `iosevka_ref` (e.g. `v35.0.0`).
- Desktop users download the zips from [Releases](https://github.com/dangpang/zira-font/releases).

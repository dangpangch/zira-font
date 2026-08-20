# 发布指南

修改字体后如何发布新版本。

[English](RELEASING.md)

## 1. 修改字体

编辑 `private-build-plans.toml`（字型 variants、字重、斜体等），然后提交推送：

```bash
git add private-build-plans.toml
git commit -m "feat: adjust Zira Sans variants"
git push
```

## 2. 发布新版本

```bash
./release.sh 0.0.2   # 版本号必须递增（release.sh 拒绝复用已有 tag）
```

## 3. 全自动完成

`./release.sh` 推送 `v*` tag 后，两个 workflow 依次自动执行：

1. **Release Zira Fonts**（`build-fonts.yml`）
   - 检查 `private-build-plans.toml` 与上个发布 tag 是否有差异——未修改则跳过构建。
   - 构建字体（TTF + WOFF2），创建 GitHub Release `v0.0.2`（含 `zira-ttf.zip` / `zira-woff2.zip`，含族 CSS）。
2. **Publish to npm**（`publish-npm.yml`）
   - Release 成功后自动触发；先确认带版本号的 Release 存在（构建被跳过则不发）。
   - 下载 `zira-woff2.zip`，发布 `zira-font@0.0.2`（npm Trusted Publishing / OIDC 优先，`NPM_TOKEN` 作为引导期兜底）。

## 网页项目这边

- **`@latest` URL** —— 无需任何操作，发布后自动生效：

  ```html
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/zira-font@latest/zira/fonts.css">
  ```

- **固定版本 URL**（如 `@0.0.1`）—— 手动把版本号改成新版；或改用 semver 范围（`@0`、`@0.0`）自动更新。

## 要点

- 只改了构建系统（workflow/脚本）而没改字体：不需要发版；即使打了 tag，`private-build-plans.toml` 未变会让构建自动跳过（不建 Release、不发 npm）。
- 想用新的 Iosevka 版本构建：手动触发 **Release Zira Fonts**，填 `version` + `iosevka_ref`（如 `v35.0.0`）。
- 桌面用户：从 [Releases](https://github.com/dangpang/zira-font/releases) 下载新版本的 zip。

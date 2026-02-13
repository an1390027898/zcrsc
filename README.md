# 主持人手册（本地/网页版）

这是一个**单文件 HTML** 应用（当前内置版本：`v2.6.38`），可直接在浏览器打开使用，也可部署到 **GitHub Pages** 作为在线版本。

## 目录结构

- `index.html`：主程序（直接打开即可运行）
- `.github/workflows/pages.yml`：自动部署到 GitHub Pages
- `package.json`：可选（用于本地启动一个静态服务器，避免某些浏览器限制）
- `LICENSE`：MIT

## 本地打开（最简单）

双击打开 `index.html` 即可。

> 如果遇到浏览器对本地文件的限制（如音频/文件读取），建议用“本地静态服务器”方式打开（见下）。

## 用静态服务器方式打开（推荐）

需要安装 Node.js（只要一次）：

```bash
npm install
npm run dev
```

然后在浏览器打开提示的本地地址（通常是 `http://127.0.0.1:5173`）。

## 部署到 GitHub Pages（自动）

1. 在 GitHub 新建仓库（建议：`host-handbook`）。
2. 把本仓库文件上传/推送到 `main` 分支。
3. 进入仓库 **Settings → Pages**：
   - Build and deployment 选择 **GitHub Actions**
4. 之后每次 push 到 `main`，都会自动发布到 Pages。

发布成功后，Pages 地址类似：
`https://<你的用户名>.github.io/<仓库名>/`

## 版本管理建议

- 每次改动后更新 `index.html` 内的版本号显示（若有）
- 在 `CHANGELOG.md` 里记录改动
- GitHub Releases 可发布 zip 包给他人下载

---
如需把它打包成桌面端（Windows/macOS）或支持自动更新，可在此仓库基础上继续加 Electron/Tauri 构建。

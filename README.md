# 部署「晨序」到 GitHub Pages（https）

本目录就是可以直接推上 GitHub Pages 的站点根目录：`index.html` 是整份应用（单文件、资源全内联、不需要构建），`.nojekyll` 让 Pages 跳过多余的 Jekyll 处理。

## 方式 A：网页上传（不需要命令行、不需要 Token，2 分钟）

1. 登录 GitHub → 右上角 `+` → `New repository`。
2. 仓库名随意（例如 `chenxu`），可见性选 **Public**（免费账户的 Pages 只对 public 仓库开放），不要勾选 README，点 `Create repository`。
3. 进入仓库 → `Add file` → `Upload files` → 把本目录的 `index.html` 拖进去（9.1MB，网页上传单文件上限 25MB，没问题）→ 下方 `Commit changes`。
4. 再 `Add file` → `Create new file` → 文件名填 `.nojekyll` → 内容留空 → `Commit changes`。
5. 仓库 `Settings` → 左侧 `Pages` → `Build and deployment` 的 Source 选 **Deploy from a branch** → Branch 选 **main**、目录选 **/ (root)** → `Save`。
6. 等 1–2 分钟（Actions 里能看到 deploy 完成），访问：
   `https://<你的用户名>.github.io/<仓库名>/`

第一次打开时 9MB 页面要下载几秒，之后有浏览器缓存会快很多。

## 方式 B：命令行推送（本机已装 git、且已有仓库地址时）

```bash
cd gh-pages-site
git init
git add .
git commit -m "deploy chenxu app"
git branch -M main
git remote add origin https://github.com/<用户名>/<仓库名>.git
git push -u origin main
```

推送后同样到 `Settings → Pages` 选 `main` / `/ (root)` 并 Save。

## 更新版本

把新的 `index.html` 覆盖进去（网页上 `Upload files` 再传一次，或 `git commit` 一次），Pages 会自动重新发布，通常 1 分钟内生效。

## 说明

- 页面是纯静态单文件，**没有后端**，所有功能（课表导入、三餐、OCR、七项工具、内嵌/跳转）都在浏览器本地跑；数据存在各自浏览器的 `localStorage` 里，不会上传服务器。
- 翻译功能需要联网调用公开接口；GitHub Pages 是 https 源，跨域请求可用。
- 想再拿去生成 APK：把 Pages 的 https 地址填进 PWABuilder 即可；也可以继续用之前那份 `晨序-APK打包工程.zip` 在 Android Studio 里出包。
# 云端部署说明（固定 HTTPS 网址 + 主屏幕安装）

这个文件夹就是可直接上传的静态网站，包含：
- `index.html`：总入口页（三个小测）
- `digestive/`：基础医学 · 消化系统
- `movement/`：基础医学 · 概述与运动系统
- `maogai/`：毛概 · 六套模拟卷

每个小测文件夹内都有 `index.html`、`quiz.html`、`manifest.webmanifest`、`sw.js` 和图标，首次打开后由 Service Worker 缓存，可离线使用。

## 方法一：Cloudflare Pages（推荐，免费，支持直接拖文件夹）
1. 打开 https://dash.cloudflare.com/ ，注册/登录。
2. 左侧进入 **Workers & Pages** → **Create** → **Pages** → **Upload assets**（直接上传）。
3. 项目名填一个自己记得住的英文名（例如 `my-quiz`）。
4. 把本文件夹里的 **所有文件和文件夹** 拖进去上传，点 **Deploy site**。
5. 部署完成后会得到 `https://项目名.pages.dev`。用 iPhone Safari 打开：
   - `https://项目名.pages.dev/digestive/`（消化系统）
   - `https://项目名.pages.dev/movement/`（运动系统）
   - `https://项目名.pages.dev/maogai/`（毛概六套卷）
6. 在每个页面点 Safari 底部“分享” → “添加到主屏幕”。

## 方法二：GitHub Pages
1. 新建仓库，把本文件夹内容上传到仓库根目录。
2. Settings → Pages → Branch 选择 `main` / `root` → Save。
3. 等 1—2 分钟后访问 `https://用户名.github.io/仓库名/digestive/`。

## 注意
- 必须通过 **HTTPS** 访问才能安装到主屏幕和离线缓存；不要用 `file://` 打开。
- 三个小测记录各自独立保存在当前浏览器；换设备或清理 Safari 网站数据前，先在首页复制“完整记录码”或下载 JSON 备份。
- 更新题库时重新上传整个文件夹即可；Service Worker 会自动换新缓存，旧记录保留（记录按小测名/key 存储，与文件版本无关）。

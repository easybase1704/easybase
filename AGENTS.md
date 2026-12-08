# 原基科技官网（easybase）发布与维护规则

## 1. 双链路发布（强制）

本仓库线上同时维护两条发布链路，**任何官网内容或代码更新发布时必须两条全部完成**，不可只推主仓库：

1. **主仓库（ECS 自动部署 + Gitee 镜像）**
   - 仅暂存本次改动文件（严禁把未跟踪的 `原基网站/` 目录提交进仓库）。
   - `git commit` 后执行 `git push` 推送至 `master` 分支，触发 `.github/workflows/deploy.yml` 自动构建并部署到 ECS。
2. **GitHub Pages（`https://easybase1704.github.io/`）**
   - 本地 `_site-user/` 是独立 Git 仓库（`https://github.com/easybase1704/easybase1704.github.io.git`）。
   - 必须以空 `BASE_PATH` 重新构建到 `_site-user` 并推送其 `main` 分支：
     ```powershell
     $env:BASE_PATH = ""; npm run build:pages
     git -C _site-user add -A
     git -C _site-user commit -m "<与主仓库一致的提交说明>"
     git -C _site-user push origin main
     ```

## 2. 新闻发稿规范

- **数据文件**：在 `src/_data/news.json` 的 `articles` 顶部新增条目，`oid` 顺序递增，同步补齐英文站字段（`titleEn`、`descriptionEn`、`bodyEn`）。
- **正文清洗**：公众号源稿入官网时，保留忠于源稿的正文与产品图，去除公众号评论区互动引导、“关于原基科技”固定尾栏及二维码尾图。
- **配图规格**：统一转为 `800px` 宽 WebP 存入 `src/images/news/`，按 `news-<oid>-thumb.webp`（优先用场景图）与 `news-<oid>-body-01.webp`... 命名。
- **发布前校验**：推送前先运行 `npm run build`，确认 `_site/news/` 与 `_site/en/news/` 中英文详情页及图片均已生成且无报错。

# AGENTS.md

双语个人技术博客（`https://blog.fullstackjam.com`，Zola 静态站），附带独立子目录 `comments/` 的 Cloudflare Worker 评论代理（`https://comments.fullstackjam.com`）。评论 Worker 细节见 [comments/readme.md](comments/readme.md)。

## 常用命令

```bash
# Zola 博客站（仓库根目录）
zola serve                              # 本地预览（含热重载）
zola check --skip-external-links        # 快速检查构建与站内链接（裸 zola check 会联网爬外链）
zola build                              # 生成 public/ 静态产物

# 评论 Worker（在 comments/ 目录，Node 22 + npm）
cd comments && npm install
cd comments && npx tsc --noEmit         # TypeScript 类型检查
cd comments && npx eslint src/          # Airbnb TypeScript ESLint
cd comments && npx wrangler dev         # 本地调试评论 Worker
```

## 目录结构

| 路径 | 职责 |
| --- | --- |
| `config.toml` | Zola 站点配置（默认 `zh`，启用 `en` 双语与 RSS） |
| `content/YYYY/` | 按年份归档的文章，双语成对存放（`<slug>.md` 与 `<slug>.en.md`） |
| `content/pages/` | 独立静态页面 |
| `templates/` | Zola HTML 模板（`base.html`、`list.html`、`page.html`、`post.html`、`mermaid.html`） |
| `static/images/` | 文章插图，双语自定义 SVG 按 `<name>.svg` 与 `<name>.en.svg` 成对维护 |
| `static/CNAME` | GitHub Pages 自定义域名绑定 |
| `comments/` | 独立的 GitHub Issues 评论 OAuth/API 代理 Worker（`src/index.ts`、`wrangler.toml`） |

## 约束与边界

- **双语一致性**：修改或新增含中英文版本的文章/图示时，明确是否同步更新对应语言版本，保持 front matter、slug 与图片引用一致。
- **评论 Worker 变量真源**：`comments/wrangler.toml` 中的 `[vars]`（`GITHUB_APP_CLIENT_ID`、`REPO`）会在每次部署时覆盖 Cloudflare 面板手工变量；`GITHUB_APP_CLIENT_SECRET` 仅通过 GitHub Actions `comments-worker` 环境的 `GH_APP_CLIENT_SECRET` 注入，严禁写入 `wrangler.toml` 或提交到 Git。
- **自动部署边界（先确认）**：
  - 推送 `master` 且改动非 `comments/**` 会触发 `.github/workflows/main.yml` 自动发布到 `gh-pages`。
  - 推送 `master` 且改动 `comments/**` 会触发 `.github/workflows/comments.yml` 自动部署评论 Worker。
  - 直接推送 `master`、修改 `static/CNAME` 或在 `comments/` 手工执行 `npx wrangler deploy` 前须确认。

## 交付验证

- 改博客内容/模板/配置：运行 `zola check --skip-external-links` 或 `zola build`，确认无构建错误、断链或静态资源路径缺失。
- 改 `comments/`：在 `comments/` 运行 `npx tsc --noEmit` 与 `npx eslint src/`。

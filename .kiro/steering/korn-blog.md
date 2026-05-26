---
inclusion: always
---

# Korn 博客项目约定

这个仓库是 Korn 的个人博客，从 [qiaomu-blog-opensource](https://github.com/joeseesun/qiaomu-blog-opensource) fork 而来并做品牌化与功能演进。下面的约定影响后续所有改动。

## 品牌

- **博客名**：Korn's 分享间
- **博主**：Korn（GitHub：[@kornpng](https://github.com/kornpng)）
- **域名**：[korn.best](https://korn.best)
- **小红书**：<https://xhslink.com/m/1gbLMthUv8B>
- **定位**：AI 知识分享 · 博客解析 · 随笔
- **语言**：中英双语，以中文为主

## 主题

- 默认首页主题：`editorial`（杂志编辑风）
- 4 套主题全部保留，访客可在导航栏切换
- 主题切换组件：`components/ThemeDropdown.tsx`

## 双语策略（当前阶段）

- **轻量版**：内容靠分类/标签区分语言（例如 `中文` / `English`），UI 文案保留中文为主
- 暂不引入 i18n 路由（`/zh/...` `/en/...`），等内容量足够再升级

## 编辑约定

- 品牌文案集中在以下文件，改任何一个时检查相关文件保持一致：
  - `app/layout.tsx`（metadata / OG / Twitter card）
  - `app/[slug]/page.tsx`（文章 metadata / JSON-LD）
  - `components/SiteHeader.tsx`（默认 nav）
  - `components/SiteFooter.tsx`（footer 文案 + 小红书入口）
  - `components/themes/HomeVariantB.tsx`（杂志风 masthead / nav / footer strip）
  - `components/themes/HomeVariantC.tsx`（终端风 banner / prompt / nav）
  - `db/seed-template.sql`（新部署的默认 site_settings）
  - `public/manifest.json`（PWA 名称）
  - `README.md`、`package.json`
- **默认导航**：GitHub（kornpng）+ 小红书 + RSS。Korn 暂未提供 Twitter/X，**不要**默认放 Twitter。
- `ecosystem/obsidian-publisher/*` 是独立工具，可单独发布、单独迭代，不要和博客本体改动混进同一个 PR。

## 与上游的关系

- upstream：`https://github.com/joeseesun/qiaomu-blog-opensource`
- 通用功能改进或 bug 修复优先考虑回流到上游
- 品牌、内容、定位相关改动留在本 fork

## 我（AI 助手）的工作模式

- 改动按"小步 PR"推进，每个 PR 干一件事，方便 review
- 永远不直接推 main，始终新分支 + PR
- 推 PR 前用 `git status` / `git log --oneline` 自检分支干净

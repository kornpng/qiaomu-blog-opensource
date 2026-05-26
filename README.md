# Korn's 分享间

> AI 知识分享 · 博客解析 · 随笔 · 中英双语

这是 [Korn](https://github.com/kornpng) 的个人博客源码，部署在 Cloudflare Workers，前后台一体的中英双语写作空间。

- 在线访问：<https://korn.best>
- GitHub：<https://github.com/kornpng>
- 小红书：<https://xhslink.com/m/1gbLMthUv8B>

## 致谢与上游

本项目基于 [@joeseesun](https://github.com/joeseesun) 开源的 [qiaomu-blog-opensource](https://github.com/joeseesun/qiaomu-blog-opensource) 二次开发，保留了原项目的核心架构与功能：前后台双编辑器、AI 写作辅助、AI 生图、4 套首页主题、全文检索、API Token、外部发布生态。在此向原作者表达感谢。

非品牌相关的功能改进与 bug 修复优先回流到上游仓库。

## 技术栈

- **Web**：Next.js 16 / React 19 / TypeScript / Tailwind CSS v4
- **编辑器**：Tiptap 3 + Novel
- **数据**：Cloudflare D1（SQLite + FTS5）+ R2 对象存储
- **部署**：OpenNext for Cloudflare Workers
- **AI**：OpenAI 兼容协议（多 provider 可配置）

## 开发

```bash
# 安装依赖
pnpm install

# 本地开发
pnpm dev

# Cloudflare 本地预览（含 D1/R2 绑定）
pnpm preview

# 部署
pnpm deploy
```

详细部署步骤参见 [DEPLOY.md](./DEPLOY.md)。

## 项目约定

本仓库的品牌、主题、双语策略约定记录在 [`.kiro/steering/korn-blog.md`](./.kiro/steering/korn-blog.md)，所有改动遵循其中规范。

## License

MIT，与上游一致。

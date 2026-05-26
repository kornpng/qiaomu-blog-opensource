# 部署指南 · Korn's 分享间

部署运行时：**OpenNext + Cloudflare Workers**。资源全部托管在 Cloudflare 免费/低成本套餐。

---

## TL;DR — 第一次部署 Korn 博客

跟着下面 7 步走，就能把 `https://korn.best` 跑起来。

```bash
# 1) 安装依赖
npm install

# 2) 准备本地环境变量
cp .env.example .env.local
# 编辑 .env.local，至少改 ADMIN_PASSWORD / ADMIN_TOKEN_SALT / AI_CONFIG_ENCRYPTION_SECRET

# 3) 登录 Cloudflare
npx wrangler login

# 4) 初始化 D1 + R2 + 写入默认 site_settings
npm run cf:init -- --site-url=https://korn.best

# 5) 配置线上 secrets（分别交互式输入，敲完回车）
npx wrangler secret put ADMIN_PASSWORD -c wrangler.local.toml
npx wrangler secret put ADMIN_TOKEN_SALT -c wrangler.local.toml
npx wrangler secret put AI_CONFIG_ENCRYPTION_SECRET -c wrangler.local.toml
# 可选：如果你想用 OpenAI 之类的外部 AI
npx wrangler secret put AI_API_KEY -c wrangler.local.toml

# 6) 生成类型并部署
npm run cf-typegen
npm run build
npm run deploy
```

部署成功后会拿到一个 `https://korn-blog.<你的子域>.workers.dev` 临时地址，可以先用它验证站点能开。

### 7) 绑定自定义域 `korn.best`

去 Cloudflare Dashboard：

1. 把 `korn.best` 添加到你的 Cloudflare 账号（如果还没添加）
2. 打开 **Workers & Pages → korn-blog → Settings → Domains & Routes**
3. 点 **Add → Custom Domain**，填 `korn.best`
4. 等 DNS 生效（通常几分钟），打开 <https://korn.best> 应该就是首屏「Korn's·分享间」杂志风

---

## 默认资源名

| 资源 | 默认名 | 改这里 |
|---|---|---|
| Worker | `korn-blog` | `wrangler.toml` 顶部 `name` |
| D1 | `korn-blog-db` | `scripts/cf-init.sh` 或 `--db-name=` |
| R2 | `korn-blog-images` | 同上或 `--r2-name=` |
| KV (可选) | `korn-blog-cache` | 同上或 `--kv-name=` |
| Queue (可选) | `korn-blog-background-jobs` | `wrangler.toml` 注释段 |

如果你 Cloudflare 账号里这些名字已经被占用，传参数覆盖：

```bash
npm run cf:init -- --site-url=https://korn.best --db-name=korn-blog-db-2
```

---

## 必填的 secrets

| Secret | 用途 | 怎么生成 |
|---|---|---|
| `ADMIN_PASSWORD` | 后台 `/admin` 登录密码 | 你自己定，建议 16 位以上 |
| `ADMIN_TOKEN_SALT` | 管理员 token 签名盐 | `openssl rand -hex 32` |
| `AI_CONFIG_ENCRYPTION_SECRET` | 加密保存 AI provider Key | `openssl rand -hex 32` |
| `AI_API_KEY` (可选) | 外部 AI 服务 key（OpenAI 等） | 从对应 provider 申请 |

> 务必给 `AI_CONFIG_ENCRYPTION_SECRET` 一个独立、固定的值，不要和 `ADMIN_TOKEN_SALT` 复用。一旦改动，已保存在 D1 里的 AI Provider Key 会无法解密，需要在后台 `/admin/settings` 重新填。

---

## 本地预览（包含 Cloudflare 绑定）

```bash
npm run preview
```

脚本会优先读 `wrangler.local.toml`。需要先跑过 `cf:init`，否则会报缺少 D1/R2 绑定。

如果只想看 Next.js 层的样式（不需要数据库），用：

```bash
npm run dev
```

打开 <http://localhost:3000> 就行，但分类、文章列表会是空的。

---

## 日常更新流程

```bash
git pull
npm install
npm run verify         # lint + test + build
npm run deploy
```

---

## 常见问题

### `npm run deploy` 报缺少 D1 或 R2 绑定

说明 `wrangler.local.toml` 没生成或绑定缺失。重跑：

```bash
npm run cf:init -- --site-url=https://korn.best
```

### 后台登录提示「鉴权未配置完成」

至少补齐这两个 secret：

```bash
npx wrangler secret put ADMIN_PASSWORD -c wrangler.local.toml
npx wrangler secret put ADMIN_TOKEN_SALT -c wrangler.local.toml
```

### AI Provider 已保存的 Key 无法解密

`AI_CONFIG_ENCRYPTION_SECRET` 被改过。**固定**这个值，去 `/admin/settings` 重新填一次 AI Key 即可。

### RSS / sitemap / canonical 指向错域名

检查这两处的 `NEXT_PUBLIC_SITE_URL`：

- `.env.local`（影响本地）
- `wrangler.local.toml`（影响 Workers 运行时）

两处必须都是 `https://korn.best`。

### 想换默认主题

后台 `/admin/settings → 主题管理`，4 套主题随便切。Editorial（杂志风）是 Korn 博客的默认。

---

## 相关文件

- `wrangler.toml` — 模板配置（提交到仓库）
- `wrangler.local.toml` — 真实资源绑定（**不要**提交，已在 `.gitignore`）
- `scripts/cf-init.sh` — Cloudflare 资源初始化脚本
- `scripts/cf-deploy.sh` — 部署脚本（被 `npm run deploy` 调用）
- `scripts/cf-preview.sh` — 本地预览脚本
- `.kiro/steering/korn-blog.md` — 项目品牌与编辑约定

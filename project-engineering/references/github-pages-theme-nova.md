# vitepress-theme-nova 文档站与 GitHub Pages

主题仓库：https://github.com/Sinosaurus/vitepress-theme-nova

## 1. 接入前核对版本（必须）

主题在持续更新，**不要照抄旧项目里的版本号**。先读取主题仓库当前 README 与 `package.json`：

```bash
gh repo view Sinosaurus/vitepress-theme-nova --json defaultBranchRef
gh api repos/Sinosaurus/vitepress-theme-nova/contents/README.md --jq .content | base64 --decode
gh api repos/Sinosaurus/vitepress-theme-nova/contents/package.json --jq .content | base64 --decode
```

确认 README 给出的已验证安装组合、`peerDependencies` 的 VitePress/Vue 范围以及 Node 要求，然后用精确版本安装到项目（通常是 devDependencies）：

```bash
npm install -D vitepress-theme-nova vitepress@<主题验证版本> vue@<主题验证版本>
```

若仓库已有 VitePress 或其他文档框架，先评估是否迁移；用户要求使用本主题时同步更新相关脚本与旧配置，避免双主题/双站。`package-lock.json` 必须提交。主题的 Mermaid 支持通过其依赖提供，按主题文件实际 import；不要额外叠加冲突的旧 Mermaid 插件。

## 2. 目录结构

```text
docs/
  .vitepress/
    config.ts
    theme/index.ts
  public/logo.svg
  index.md
  guide/getting-started.md
  ...
```

中文内容默认；站点名称、导航、侧栏、footer 与项目一致，不保留模板占位文字。只链接确实存在的页面。

## 3. 配置接入（按主题当前文档的导出名为准）

当前版本（接入时以仓库实际文档复核）的典型写法：

```ts
// docs/.vitepress/config.ts
import { readFileSync } from 'node:fs'
import { fileURLToPath } from 'node:url'
import { defineConfigWithTheme } from 'vitepress'
import { themeMarkdown, themeViteConfig } from 'vitepress-theme-nova/node'
import type { ThemeConfig } from 'vitepress-theme-nova'

const pkg = JSON.parse(readFileSync(new URL('../../package.json', import.meta.url), 'utf8')) as { version: string }
const version = pkg.version

export default defineConfigWithTheme<ThemeConfig>({
  lang: 'zh-CN',
  title: '<项目名>',
  description: '<中文定位>',
  base: '/<repo>/', // <owner>.github.io 或自定义域名根路径时用 '/'
  vite: themeViteConfig(),
  markdown: {
    config(md) {
      themeMarkdown(md, {
        demoRoot: fileURLToPath(new URL('../examples', import.meta.url)),
        mermaidNativeLabels: true,
      })
    },
  },
  themeConfig: {
    logo: '/logo.svg',
    navTags: [{ text: `v${version}`, tone: 'brand' }],
    search: { provider: 'local' },
    socialLinks: [{ icon: 'github', link: 'https://github.com/<owner>/<repo>' }],
    nav: [
      { text: '首页', link: '/' },
      { text: '指南', link: '/guide/getting-started' },
    ],
    sidebar: {
      '/guide/': [
        {
          text: '指南',
          items: [
            { text: '快速开始', link: '/guide/getting-started' },
          ],
        },
      ],
    },
    outline: { label: '本页目录' },
  },
})
```

```ts
// docs/.vitepress/theme/index.ts
import 'vitepress-theme-nova/style.css'

export { default } from 'vitepress-theme-nova'
```

要点：

- 如果项目暂无 Mermaid/示例需求，仍按主题要求保留 `themeMarkdown`/`demoRoot`（目录必须存在，可放一个真实示例或必要的占位文件），或按主题当前说明去掉对应选项；不要留下指向不存在目录的配置。
- `navTags` 读取根 `package.json#version`，发版更新版本号后导航标签自动一致，不在文档中重复维护版本号。
- 项目站 `base` 必须为 `/<repo>/`，否则 Pages 子路径下 CSS/JS/图片会 404；`<owner>.github.io` 仓库或自定义域名用 `/`。站内链接建议用 Markdown 根路径/相对路径让 VitePress 处理 base；logo 文件放 `docs/public/`，主题会按站点方式处理；手写 `head` 里的绝对 href 要自己拼 base。
- Mermaid 标签内含 `<br/>`、`<b>` 等 HTML 或特殊符号时，开启 `mermaidNativeLabels: true` 避免 Mermaid 严格 XML 解析失败。优先用简单标签或真实换行，必要时用原生标签开关。
- 只把公开可展示的示例放到 `docs/examples`；构建会扫描该目录，避免把密钥、内部路径或不希望公开的文件放进去。
- 有 `public/` 之外的绝对资源路径时逐项检查 `base`。

## 4. 脚本与依赖

```json
{
  "scripts": {
    "docs:dev": "vitepress dev docs",
    "docs:build": "vitepress build docs",
    "docs:preview": "vitepress preview docs"
  }
}
```

将 `npm run docs:build` 加入 `check`（最后一步即可）。先在本地构建并处理死链/解析警告；如果项目有外部站点或 base 差异，用 `docs:preview` 检查实际路径。注意 VitePress 2 alpha 的行为以当前安装版本为准，不凭旧版本记忆改配置。

## 5. GitHub Pages 部署

1. 复制 [templates/workflows/deploy-docs.yml](../templates/workflows/deploy-docs.yml) 到 `.github/workflows/deploy-docs.yml`。
2. 仓库 Settings → Pages → Build and deployment → Source 选 **GitHub Actions**。这一步是平台设置，不由 workflow 文件自动替代；可用 `gh api repos/<owner>/<repo>/pages` 读回 `build_type: "workflow"`。尚未建 Pages 站时按 GitHub API/界面启用（需要授权）。
3. workflow 权限：`contents: read`、`pages: write`、`id-token: write`；`concurrency.group: pages`；构建 job 产出 `docs/.vitepress/dist`，deploy job 使用 `actions/deploy-pages` 输出 URL。
4. 首次运行可在 Actions 手动 `workflow_dispatch`，或 push main 触发。读取 `gh run list --workflow deploy-docs.yml`/`gh run view <id>` 确认成功。
5. 真实访问 `https://<owner>.github.io/<repo>/` 并检查关键页面/导航/logo 是否 200 且包含本次内容；必要时查看 Pages API 的 `html_url` 与 deployment status。仅本地 `docs:build` 成功不能说明 Pages 已上线。

## 6. 将 About 指向文档站

在 Pages 实际可访问后，按 [readme-about-bilingual.md](readme-about-bilingual.md) 把 `homepage` 设为该 URL，并同步 `package.json#homepage` 与 README 文档链接。若自定义域名，先确认 DNS/TLS 与 Pages 设置，再把 About 改为最终地址。

## 7. 常见故障

- **构建报主题导出不存在**：主题 API/入口在版本间可能演进。重新读 `vitepress-theme-nova` 当前 README 与包 exports，不要猜；升级或回退到文档匹配版本。
- **页面样式丢失/链接 404**：`base` 与 Pages 路径不匹配；检查 `docs/.vitepress/config.ts` 和构建产物 `dist/index.html` 的资源前缀。
- **Mermaid 报标签解析错误**：含 HTML 的标签开启 `mermaidNativeLabels` 或改写图表标签。
- **Pages workflow 403**：Settings→Pages Source 未设为 GitHub Actions，或 workflow 缺少 `pages: write`/`id-token: write`/environment 配置。
- **部署后仍是旧内容**：先看最新 run 是否对应目标 commit，再排除 CDN/浏览器缓存；等待传播后重新请求验证。

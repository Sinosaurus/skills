---
name: project-engineering
description: 新项目工程化与开源发布标准流程：配置 lint、格式化、类型检查、测试、本地推送校验与 GitHub Actions CI/CD；使用 vitepress-theme-nova 建设中文文档站并部署 GitHub Pages；维护英文默认 README、中文 README 与 GitHub About；配置 npm Trusted Publishing，通过本地构建、打 tag、推送触发自动发包，并在发布成功后默认非阻塞创建 GitHub Release。用于新建项目初始化、现有项目补齐工程化、搭建文档站或首次/后续 npm 发版。
whenToUse: 用户要求新建项目工程化、配置 lint/格式化/测试/推送校验、配置 GitHub CI/CD、用 vitepress-theme-nova + GitHub Pages 部署文档、编写双语 README 和 About、配置 npm 自动发布，或准备发版、打 tag、发布 npm 包或生成 GitHub Release 时加载。
---

# 项目工程化标准流程

## 目标与默认标准

把一次性配置固化为仓库里的脚本、配置、工作流和文档；外部平台只保留必要设置，不把 token 或密码写进仓库。

| 领域 | 默认标准 |
| --- | --- |
| 运行时与包管理 | Node.js 24、npm，提交 lockfile；已有项目沿用其版本与包管理器 |
| 代码质量 | TypeScript 严格模式；oxlint + oxfmt；类型检查、lint、格式检查、测试都必须有独立脚本 |
| 聚合检查 | `npm run check` 依次覆盖 typecheck、lint、format:check、test、build（有文档站时含 docs:build） |
| 本地校验 | lefthook：pre-commit 检查格式与 lint，pre-push 执行完整 `npm run check` |
| CI | GitHub Actions：分支 push 与 PR 触发，安装依赖后执行 `npm run check` |
| 文档 | 中文 VitePress + `vitepress-theme-nova`，GitHub Pages 部署；项目站点 `base: '/<repo>/'` |
| README 与 About | 根 `README.md` 用英文；`README.zh-CN.md` 为中文；两者顶部互链；GitHub About 用英文 description，homepage 指向文档站，topics 用英文小写 |
| npm 发布 | 公共包用 npm Trusted Publishing（GitHub Actions OIDC）；本地只做检查、版本提交、tag 和推送，发布由 tag 触发的 workflow 完成 |
| GitHub Release | npm 发布成功后默认尝试创建对应版本的 Release（自动生成 notes，预发布标 prerelease，纯库不附构建产物）；失败不阻塞 npm 发布主流程，可单独补建 |

这些是默认值，不是覆盖既有约定的理由。先识别仓库现状，再补齐缺口。

## 边界与原则

- **先读后改**：先看 `AGENTS.md`/`CONTRIBUTING.md`、`package.json`、lockfile、`.github/workflows/`、`docs/`、README、LICENSE、git hooks、仓库 about 和现有部署方式。已有且可用的配置优先复用，不重复引入第二套工具。
- **外部写入需要授权**：创建仓库、改 GitHub About/Pages/保护规则、首次配置 npm Trusted Publisher、push、打 tag 发布都属于外部变更。用户明确要求“完成全流程/发布”时可执行相应步骤；只有“生成配置”时停在本地并列出待执行项。不要因一次授权就擅自改无关仓库、改仓库可见性或删除 secret。
- **秘密不落盘**：不提交 `NPM_TOKEN`、npm 登录凭据、PAT 或验证码。npm 自动发布优先纯 OIDC；首次发布遇到 bootstrap 时按参考文档处理，完成后不留下长期 token。
- **本地通过不等于已发布**：发布态只以 npm registry 可查询/可安装、workflow 成功、Pages 实际可访问为准。npm 新版本上线可能延迟数分钟，不要立即重复发布。
- **GitHub Release 默认但不阻塞**：npm 发布成功后默认尝试创建 GitHub Release，作为可读的版本说明页；它不是 npm 发布的前置条件。Release 创建失败不使 npm 发布 job 失败，不回滚已发布版本，也不重复发布同版本；保留为可单独补建的后续动作。
- **真实构建**：用项目真实构建和真实页面/包验证，不用 mock 结果代替。
- **默认中文沟通**，命令、标识符、错误原文保持原样；代码注释和文档使用中文（README 英文版除外）。

## 第一步：识别任务入口

先向用户确认或从仓库读取以下最少信息，缺省值仅在不存在既有约定时采用：

1. 仓库 `owner/repo`、可见性、是否已有代码与默认分支（默认 `main`）。
2. 项目形态：应用/CLI/库；是否发布到公共 npm，包名与 scope 是否需要公开访问。
3. 运行时、包管理器、测试框架、文档导航结构与许可证（已有则沿用；新项目默认 Node 24 + npm + Vitest；许可证必须由用户确认，不要凭空添加）。
4. 文档站地址：项目 Pages 默认 `https://<owner>.github.io/<repo>/`；`<owner>.github.io` 仓库或自定义域名时相应改 `base` 和地址。

不要为了走完流程重复盘问已经明确或可读到的信息。一次只问会阻塞执行的缺项。

如果本地还没有 Git 仓库或远端：确认可见性、owner/repo 与许可证后，按授权初始化（示例：`git init -b main`、补齐 `.gitignore` 与首个提交，使用 `gh repo create <owner>/<repo> --source=. --remote=origin --push` 创建并推送）。公开还是私有必须由用户决定；不要擅自把已有仓库改为公开。

## 第二步：建立工程化基线

详细要求见 [references/engineering-baseline.md](references/engineering-baseline.md)。

1. 阅读现有结构，确定需要补齐的脚本。至少保证 `lint`、`format`、`format:check`、`typecheck`、`test`、`build`、`check` 有真实实现；缺测试框架时再引入 Vitest，不写空壳测试或永远成功的脚本。
2. 按项目语言选 lint/format 规则并实际跑通。oxlint 仅做静态规则检查；oxfmt 统一格式。为生成物、依赖、缓存、coverage、lockfile 配置忽略。
3. 让 `check` 成为本地与 CI 单一入口：`typecheck → lint → format:check → test → build → docs:build`（无文档站则省略最后一项）。用 `&&` 串联，任一失败即非零退出。`check` 不修改源码、不依赖 git hooks、不发布外部资源。
4. 配 lefthook，确保钩子真正安装并测试：`npx lefthook install`（或在 `prepare` 中安装），新克隆后 `npm ci` 应自动装好；若 CI 用 `--ignore-scripts`，CI 仍直接运行 `npm run check`，不依赖钩子。不要在已有 husky 等 hooks 体系上叠加 lefthook。
5. 从 [templates/workflows/ci.yml](templates/workflows/ci.yml) 复制 CI，按 lockfile、Node 版本、包管理器调整。CI 必须不含发布 secret，且无外部网络测试依赖（或明确 mock）。
6. 运行 `npm run check` 确保全绿；随后在真实 GitHub workflow 上验证一次。
7. 建议推送校验补齐两项：GitHub CI 必过 + 主分支保护（阻止强推/删除，并按协作模式决定是否要求 PR）。分支保护不是 workflow 配置，需要用户授权并读回确认；单人项目可保留直接推送 main，但 tag 发布仍必须过 CI。

## 第三步：用 vitepress-theme-nova 搭文档站

详细配置、主题接入与排障见 [references/github-pages-theme-nova.md](references/github-pages-theme-nova.md)。

1. **接入前读取主题仓库当前 README 与 `package.json` 的 `peerDependencies`**：https://github.com/Sinosaurus/vitepress-theme-nova 。以其中验证过的 VitePress/Vue 版本为准；使用精确版本安装并提交 lockfile，不沿用记忆中的旧版本组合，不直接追最新 alpha。
2. 安装 `vitepress-theme-nova`、匹配的 `vitepress` 与 `vue`（如项目还没有，装为 devDependencies）。配置 `docs/.vitepress/config.ts` 使用 `defineConfigWithTheme`、`themeMarkdown`、`themeViteConfig`；配置 `docs/.vitepress/theme/index.ts` 引入主题样式并默认导出主题。
3. 写中文文档结构：首页、快速开始/安装、使用指南、配置、API/CLI、FAQ/变更记录（按项目裁剪）。导航、侧栏与实际内容一致；没写的页面不要留死链。站点 `lang: 'zh-CN'`，从根 `package.json` 读取版本用于导航标签，避免多份版本号。
4. `base` 必须与 Pages 地址一致：项目站 `/<repo>/`，`<owner>.github.io` 或自定义域名根路径用 `/`。检查站内绝对链接、logo、公开资源路径考虑 `base`；用 `npm run docs:build` 看真实构建告警。
5. 从 [templates/workflows/deploy-docs.yml](templates/workflows/deploy-docs.yml) 复制 Pages 工作流。GitHub 仓库 Settings → Pages → Build and deployment → Source 设为 **GitHub Actions**；不要改用 gh-pages 分支提交产物。若仓库尚未启用 Pages，可在授权后用 API/界面启用并读回。
6. 推送后验证 workflow 和实际 URL：`gh run list/view`、`gh api repos/<owner>/<repo>/pages`、对页面 URL 做真实请求并确认包含新内容。首次部署或权限传播可能需要重跑/等待，不能只看 YAML 已提交。

## 第四步：英文 README、中文 README 与 About

模板与命令见 [references/readme-about-bilingual.md](references/readme-about-bilingual.md)。

1. 根 `README.md` 用英文，面向首次访问者：一句话定位、文档链接、安装/快速开始、核心用法、开发与测试、许可证。根 `README.zh-CN.md` 保持同结构高质量中文内容。两文件顶部互相链接，例如 `English | [简体中文](./README.zh-CN.md)`。中文文档站继续承担完整中文文档。
2. 项目事实同步到 `package.json` 的 `description`、`homepage`、`repository`、`bugs` 与 README；命令名、包名、Node 版本与实际配置一致。不要让模板残留占位符。
3. 仓库 About 设置在 GitHub 平台（不是仓库文件）：英文 description（与 README 一句话定位一致）、homepage 指向已部署文档站、topics 用英文小写。使用 `gh repo edit <owner>/<repo> --description ... --homepage ... --add-topic ...`，随后 `gh repo view --json description,homepageUrl,repositoryTopics` 读回确认。GitHub About 没有多语言字段，中文通过 README.zh-CN 和中文文档站提供。
4. 只在文档站真实可访问后把 About homepage 当完成；地址未部署时如实报告待办。

## 第五步：按需配置 npm Trusted Publishing

仅当项目需要发布公共 npm 包时执行。完整发布、bootstrap、验证与排障见 [references/npm-trusted-publishing.md](references/npm-trusted-publishing.md)。

1. 先完善 `package.json`：`name`、`version`、`description`、`license`、`repository`、`homepage`、`bugs`、`engines`、`files`；需要编译的包配置 `prepack` 并确认 tarball 只包含运行所需文件。用 `npm pack --dry-run --json` 和真实 pack 检查内容，再在临时目录安装该 tarball 做冒烟测试。
2. **首次发包是 bootstrap**：Trusted Publisher 需要包已存在才能配置；通过已认证维护者在本地做一次 `npm publish --access public`（或经用户同意的安全 bootstrap 方式）创建包。不要为此把长期 token 写入仓库；如临时创建 automation token，完成配置后按用户授权吊销。
3. 在 npm 包页面 Settings → Publishing access / Trusted Publisher 中授权 GitHub Actions：填写仓库 owner、repo、workflow 文件名（如 `publish-npm.yml`），环境名仅在 workflow 真的配置了 environment 时填写。确认包 publishConfig/发布目标为公共 npm registry；GitHub 仓库为公共仓库才能得到标准 provenance 自动发布流程。
4. 将 [templates/workflows/publish-npm.yml](templates/workflows/publish-npm.yml) 复制为 `.github/workflows/publish-npm.yml`（Trusted Publisher 里填同一个文件名）。`publish` job 需要 `contents: read` 与 `id-token: write`，使用 `npm publish --provenance --access public`；不依赖 `NPM_TOKEN` secret。模板另含 `github-release` job：只授予 `contents: write`，通过 `needs: publish` 在 npm 发布成功后运行，用 `gh release create --verify-tag --generate-notes` 创建对应 Release，预发布自动加 `--prerelease`；`continue-on-error: true` 让 Release 失败不阻塞主流程。保留这个默认 job；已有 Release 自动化时优先复用，并确保其失败不阻塞 npm 发布。
5. 后续发版顺序：更新版本号（`package.json` 与 lockfile、文档中固定版本示例）→ 本地 `npm run check` + `npm pack --dry-run` → 提交版本变更 → 创建与版本一致且带 `v` 前缀的 tag → 推送 main 再推送 tag → 等 CI 重跑检查、校验 tag/version、OIDC 发布成功，随后 `github-release` job 默认尝试创建 GitHub Release。
6. 发布后读回 registry 版本/tag、provenance 与临时安装结果；记录发布 run URL。GitHub Release 还要用 `gh release view <tag>` 核对存在、预发布标记和说明；若 Release job 失败，按参考文档单独补建，不重跑 npm publish。需要 `--tag next` 的预发布或 monorepo 多包发布按参考文档调整，不要默认把预发布推成 `latest`。

## 完成前自检

- [ ] 没有破坏或覆盖用户已有配置；没有把秘密写入仓库或输出到日志。
- [ ] 脚本真实执行；`npm run check`、文档构建、打包冒烟均通过，或明确列出未通过项。
- [ ] CI、文档部署、npm 发布 workflow 语法有效，触发条件/权限/Node 版本/包管理器匹配项目；npm 发布模板默认包含非阻塞的 GitHub Release job。
- [ ] 文档站可访问、About homepage 与真实文档 URL 一致，README 两种语言互相链接且无占位符。
- [ ] 若用户要求发布：npm registry 已出现目标版本，npm 发布 job 成功，实际安装/`--version`/核心命令冒烟通过，tag 指向正确提交；GitHub Release 已读回，若创建失败则明确记录且不影响 npm 发布结论。
- [ ] 向用户汇报做了什么、真实验证证据、仓库/网站/npm 链接，以及仍待用户操作的外部件（若有）。

## 参考与模板

- [工程化基线与 CI](references/engineering-baseline.md)
- [vitepress-theme-nova + GitHub Pages](references/github-pages-theme-nova.md)
- [双语 README 与 GitHub About](references/readme-about-bilingual.md)
- [npm Trusted Publishing 与发版（含默认非阻塞 GitHub Release）](references/npm-trusted-publishing.md)
- [CI 模板](templates/workflows/ci.yml) / [Pages 部署模板](templates/workflows/deploy-docs.yml) / [npm 发布与 GitHub Release 模板](templates/workflows/publish-npm.yml) / [lefthook 模板](templates/lefthook.yml)

# 双语 README 与 GitHub About

## 1. 语言与文件约定

- 根 `README.md`：**英文**，作为 GitHub 默认门面和 npm 包页说明。
- 根 `README.zh-CN.md`：**简体中文**，与英文版结构、命令、版本、链接一致。
- 两文件顶部第一行互相链接：
  - `README.md`: `English | [简体中文](./README.zh-CN.md)`
  - `README.zh-CN.md`: `[English](./README.md) | 简体中文`
- 修改一个版本的事实（安装命令、版本要求、功能、截图、链接）时同步更新另一版本，不让中文版落后成旧信息。
- 完整中文文档在 VitePress 文档站；README 中文版保持简洁入口，不复制整本站内容。
- 根 `README.md` 通常会被 npm 包页展示；英文写完整，不要把 npm 用户重定向到只有中文的说明。

## 2. 推荐结构

```markdown
# Project Name

English | [简体中文](./README.zh-CN.md)

[![CI](https://github.com/<owner>/<repo>/actions/workflows/ci.yml/badge.svg)](https://github.com/<owner>/<repo>/actions/workflows/ci.yml)

One-sentence positioning: what it does and who it is for.

[Documentation](https://<owner>.github.io/<repo>/) · [Quick start](#quick-start) · [Contributing](#development)

## Features

- Concrete capability 1
- Concrete capability 2

## Requirements

- Node.js 24+ (or the actual supported range)

## Installation / Quick start

```bash
npm install <package>
```

Shortest command that produces a useful result.

## Usage

Real examples; show expected output where useful.

## Development

```bash
npm ci
npm run dev
npm run check
```

## Documentation

Link to the Chinese VitePress site and, if applicable, English sections.

## License

[MIT](LICENSE) (match package.json and actual repository license)
```

规则：

- 第一屏就能知道“是什么、给谁用、怎么获取、文档在哪”，不把大段历史/截图堆在开头。
- 命令、包名、路径、版本与 `package.json`、CLI 帮助、文档站一致，可复制即用；不要留 `<placeholder>`。
- 徽章不是装饰：链接目标必须真实；CI badge 用实际 workflow 文件名，未部署/未发布就不要放 npm/Pages badge。
- 许可证徽章/段落与仓库 `LICENSE`、`package.json#license` 一致；没有 LICENSE 时不要写 MIT，先问用户。
- 不夸大能力，不写未实现的功能；截图/演示资源放仓库可公开的 `docs/` 或 `.github/assets/` 并使用相对路径，避免失效的外链。
- 默认不强制 Section 顺序一致到死板，但两种语言的章节标题/语义与链接必须对应。

## 3. 项目文件与 GitHub About 同步

`package.json` 至少与 README 对齐：

```json
{
  "name": "<package>",
  "description": "<English one-liner used by npm and repository metadata>",
  "homepage": "https://<owner>.github.io/<repo>/",
  "repository": { "type": "git", "url": "git+https://github.com/<owner>/<repo>.git" },
  "bugs": { "url": "https://github.com/<owner>/<repo>/issues" }
}
```

GitHub About（右侧栏）没有多语言字段：用英文 description 作为默认，homepage 填文档站，topics 用英文小写。中文内容由 `README.zh-CN.md` 与中文文档站承担，不把 About 写成中英混排。

在文档站真实可访问后，使用 `gh`（需要仓库 admin 权限）修改：

```bash
gh repo edit <owner>/<repo> \
  --description "<concise English description>" \
  --homepage "https://<owner>.github.io/<repo>/" \
  --add-topic <topic1> --add-topic <topic2>

gh repo view <owner>/<repo> --json nameWithOwner,description,homepageUrl,repositoryTopics
```

如要移除旧 topics，先读当前列表再用 `--remove-topic`，不要盲目覆盖。`gh repo edit` 只更新传入字段，不改变可见性；不要擅自 `--visibility`。若 homepage 地址尚未部署，明确列为待办，不写一个无法打开的“完成”地址。

## 4. 检查清单

- [ ] 两个 README 顶部互链且链接大小写正确（Linux/Pages 区分大小写）。
- [ ] 无模板占位符、死链、旧版本号；命令已在干净环境/临时目录验证。
- [ ] 根 README 英文、`README.zh-CN.md` 中文，两者结构与事实同步。
- [ ] `package.json` description/homepage/repository/bugs 与 README/GitHub 一致。
- [ ] `gh repo view` 读回英文 description、正确 homepage、预期 topics。
- [ ] homepage 实际返回成功且是中文文档站入口。

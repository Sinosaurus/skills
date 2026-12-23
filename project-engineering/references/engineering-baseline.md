# 工程化基线与 CI

## 1. 先检查现状

```bash
pwd
git status --short --branch
git remote -v
rg --files -g 'AGENTS.md' -g 'package.json' -g 'tsconfig*.json' -g 'oxlint*' -g 'oxfmt*' -g 'lefthook*' -g '.github/workflows/*' -g 'docs/**' | sort
```

用文本读取工具看配置文件，不要只看文件名猜。确认：

- 包管理器由哪个 lockfile 决定（`package-lock.json`=npm，`pnpm-lock.yaml`=pnpm，`yarn.lock`=yarn，`bun.lock*`=bun）；不要混用并提交多份 lockfile。
- Node 版本要求（`package.json#engines`、`.nvmrc`、`.node-version`）与 CI 一致。新项目默认 Node 24，`engines` 写实际支持范围，不写不存在的能力。
- 已有 lint、format、测试、构建命令的真实入口；不要为了“标准化”覆盖可用配置。
- 是否已有 husky、simple-git-hooks、pre-commit 等；仅保留一套 hooks。
- 哪些脚本需要外部服务或真实凭据。把它们留给集成 job，不要破坏无外部依赖的默认 `check`。

## 2. scripts 设计

新 TypeScript 项目的最小约定（按项目调整命令名，但保持语义）：

```json
{
  "scripts": {
    "dev": "tsx src/cli.ts",
    "build": "tsc -p tsconfig.build.json",
    "typecheck": "tsc --noEmit",
    "lint": "oxlint src test",
    "format": "oxfmt --write .",
    "format:check": "oxfmt --check .",
    "test": "vitest run",
    "docs:dev": "vitepress dev docs",
    "docs:build": "vitepress build docs",
    "docs:preview": "vitepress preview docs",
    "check": "npm run typecheck && npm run lint && npm run format:check && npm run test && npm run build && npm run docs:build"
  }
}
```

- `format` 可以修改文件；`format:check` 与 `check` 不得修改源码。
- `check` 是 CI 与 pre-push 的单一入口。没有文档站时删去 `docs:build`；测试太慢时可拆 job，但 PR 必跑核心校验。
- 如果 `check` 运行了 `build`，确保构建不会把未跟踪生成物留在仓库里造成脏工作区；生成物加入 `.gitignore`。
- 不要用 `|| true`、空测试、只输出成功的脚本伪装校验。
- 新项目可以先只添加真正有内容的测试；测试框架就绪但暂时无测试时，不要把“0 tests undefined”当验证通过，至少覆盖核心纯函数/CLI 冒烟。

## 3. oxlint / oxfmt

采用现有项目配置风格，不在同一仓库叠加 eslint + prettier + oxlint + oxfmt。没有既有约定时可从最小配置开始：

```json
// .oxlintrc.json
{
  "$schema": "./node_modules/oxlint/oxlintrc.json",
  "categories": { "correctness": "error", "suspicious": "warn" },
  "ignorePatterns": ["dist/**", "coverage/**", "docs/.vitepress/cache/**", "docs/.vitepress/dist/**"]
}
```

`.oxfmtrc.json` 示例：单引号、100 列、半角标点按团队习惯统一。格式化范围通过 `.oxfmtignore` 或配置排除 `dist`、`coverage`、`node_modules`、`docs/.vitepress/cache`、`docs/.vitepress/dist`、lockfile、生成产物。升级或首次引入后先执行一次格式化，再跑 lint/typecheck/test 确认没有行为变化。

## 4. lefthook 本地推送校验

[templates/lefthook.yml](../templates/lefthook.yml) 提供 pre-commit（格式检查 + lint，可并行）与 pre-push（完整 `npm run check`）。使用方式：安装 `lefthook` 为 devDependency，复制到仓库根 `lefthook.yml`，执行 `npx lefthook install` 生成 `.git/hooks/*`，再实际做一次提交/推送或 `npx lefthook run pre-push` 验证。若项目用 pnpm/yarn，把命令改成对应包管理器。

注意：

- `.git/hooks` 不入库；新环境靠安装步骤或 `prepare` 脚本自动安装。若 `prepare` 在 `npm ci --ignore-scripts` 下不运行，文档里明确新克隆需执行 `npx lefthook install`。
- hooks 是本地反馈，不替代服务端 CI。不能依赖 `--no-verify` 长期绕过；CI 与分支保护才是合并门禁。
- hook 运行时间过长会促使开发者跳过。pre-commit 保持快速（格式+lint），重检查放 pre-push/CI。

## 5. GitHub Actions CI

复制 [templates/workflows/ci.yml](../templates/workflows/ci.yml) 到 `.github/workflows/ci.yml`，按实际项目调整：

- `on`: 分支 push（`branches: ['**']`，仅分支不含 tag）和所有 PR；可加 `workflow_dispatch`。
- `permissions: contents: read` 最小权限；不引用 npm/GitHub 发布 secrets。
- `actions/checkout` 与 `actions/setup-node` 使用团队已验证的大版本；Node 与 `package.json#engines` 对齐；npm 启用 cache 加速。
- `npm ci` 使用 lockfile；`--ignore-scripts` 只有在依赖不需要安装脚本且安装后检查仍通过时使用，否则去掉。不要用 `npm install` 代替 CI 的确定性安装。
- `run: npm run check`。应用可额外构建 artifact；库不必上传构建产物，除非用户需要。
- `concurrency` 按 workflow+ref，`cancel-in-progress: true`，避免旧提交占用 runner。
- 若使用 pnpm：Setup Node 后通过 Corepack（`corepack enable`）安装 lockfile 声明的 pnpm 版本，`pnpm install --frozen-lockfile`，`pnpm check`。不要不锁版本地 `npm i -g pnpm@latest`。

首次真实推送后验证：`gh run list --workflow ci.yml --limit 3`；`gh run view <id> --exit-status`；必要时 `gh run view <id> --log-failed`。失败要修复到真实绿色，不能只报告“workflow 已添加”。

## 6. 推送校验与分支保护

“推送校验”由两层组成：

1. GitHub Actions CI 对每个分支 push / PR 实际运行。
2. 服务端保护默认分支，阻止绕过：至少禁止强推和删除；多人项目再要求 PR 与 CI 必过。单人项目可按用户偏好保留直推 main，但不要在没有授权时改变仓库设置或强制 PR 流程。

可在获得授权后通过 GitHub 仓库 Settings → Branches/Rulesets 配置，并用 `gh api repos/<owner>/<repo>/branches/main/protection` 或 rulesets API 读回。注意：GitHub 的必过状态检查名称来自实际 workflow/job（例如 `CI / verify`），先让 CI 成功跑过一次再配置。

## 7. 常见问题

- **CI 找不到命令**：脚本名或包管理器与本地不一致；以 `package.json#scripts` 为准，检查 lockfile。
- **本地绿 CI 红**：环境差异（Node、操作系统路径、时区、未提交文件、外部服务）。用固定 Node 版本、跨平台路径（`node:path`）、显式时区/临时目录，不在测试里依赖开发者机器状态。
- **npm ci 失败 lockfile 不同步**：修改 `package.json` 后重新生成并提交 lockfile，不在 CI 里退化成 `npm install`。
- **`--ignore-scripts` 后构建失败**：某依赖需要安装脚本（原生模块等）。移除该 flag 并重新验证，或明确选择可接受的替代依赖；不要静默忽略构建错误。

# npm Trusted Publishing、CHANGELOG 门禁与发版

参考：

- npm 官方说明：https://docs.npmjs.com/trusted-publishers/
- npm trusted publishing GA 公告：https://github.blog/changelog/2025-07-31-npm-trusted-publishing-with-oidc-is-generally-available/
- GitHub Actions 环境与部署保护：https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments
- Keep a Changelog 1.1.0：https://keepachangelog.com/en/1.1.0/
- Semantic Versioning 2.0.0：https://semver.org/
- GitHub CLI 手动：https://cli.github.com/manual/gh_release_create

## 0. 适用条件与原则

默认面向**公共 npm 包 + 公共 GitHub 仓库**。Trusted Publishing 用 GitHub Actions OIDC 让 npm 信任指定仓库、工作流和 GitHub Environment，不再保存长期 `NPM_TOKEN`。要求 npm CLI ≥ 11.5.1（Node 24 自带的新版 npm 通常满足；用 `npm --version` 确认，不足时升级 CLI）。私有源仓库发布时 provenance 不可用，私有 scope/组织权限也需按 npm 当前规则确认，不要想当然配置。

默认发布链路：

```text
日常改动写入 CHANGELOG.md 的 [Unreleased]
  → 发版时归档为 ## [x.y.z] - YYYY-MM-DD，并 bump package.json + lockfile
  → 本地 npm run check + CHANGELOG 校验 + npm pack --dry-run
  → 提交、打 tag vX.Y.Z、推送 main 和 tag
  → publish job（GitHub Environment: release）重新校验、OIDC 发布 npm
  → github-release job 从同一版本段落生成非阻塞的 GitHub Release
```

发版原则：

- 本地只做检查、改版本、写更新日志、提交、打 tag、推送；由 tag 触发的 GitHub Actions 从干净 checkout 重新安装、重新检查、构建并发布。
- tag 与 `package.json#version` 必须一致；Trusted Publisher 的仓库、workflow 文件名、环境名必须与真实 workflow 匹配。
- `publish` job 默认使用 GitHub Environment `release`；npm Trusted Publisher 的 Environment name 填同一个 `release`。环境名区分大小写，只改一边会导致 OIDC 校验失败。
- 不提交 token；不使用 npm 用户级 token 作为常规自动发布方式，也不把 `NPM_TOKEN` 存进环境 secrets。
- 不覆盖已发布版本；已存在的版本改代码后必须 bump 最新的 patch/minor/major。
- **更新日志是发布门禁**：每次用户可见的变更都先写入 `CHANGELOG.md` 的 `[Unreleased]`；发版时必须有对应版本的非空段落，缺失、重复、日期非法或内容为空时，`publish` job 在 `npm publish` 前失败。
- 本地通过不是发布完成；以 npm registry 出现目标版本、workflow 成功和真实安装为准。
- npm 发布成功后默认尝试创建 GitHub Release，作为可读的版本说明页，并直接用 `CHANGELOG.md` 的对应版本段落作为 notes；Release 创建失败不阻塞 npm 发布结论，不回滚、不重复发布已成功版本，需要时单独补建。

## 1. 包元数据与本地打包冒烟

`package.json` 示例字段：

```json
{
  "name": "@scope/package-name",
  "version": "1.0.0",
  "description": "English one-liner",
  "license": "MIT",
  "type": "module",
  "bin": { "my-cli": "./dist/cli.js" },
  "files": ["dist", "README.md", "LICENSE"],
  "engines": { "node": ">=24" },
  "repository": { "type": "git", "url": "git+https://github.com/<owner>/<repo>.git" },
  "homepage": "https://<owner>.github.io/<repo>/",
  "bugs": { "url": "https://github.com/<owner>/<repo>/issues" },
  "scripts": {
    "prepack": "npm run build"
  },
  "publishConfig": { "access": "public" }
}
```

要点：

- Scoped 包公开发布需要 `publishConfig.access: "public"` 或 CLI `--access public`；私有包不应走公共发布流程。
- `files` 白名单只包含运行所需文件、README、LICENSE；检查 build 输出/依赖声明，不要把源码、测试、本地凭据、`.env`、临时目录打进 tarball。
- 有构建步骤的包用 `prepack` 或 `prepare` 确保 tarball 包含最新 `dist/`，并在 CI 发布前 `npm run check` 验证。无构建的纯 JS 包不需要虚无的 prepack。
- `bin` 指向文件要有 shebang、可执行权限（npm pack 通常处理）与 ESM/CJS 兼容配置；CLI 实际运行验证。
- `engines`、`peerDependencies` 与实际要求一致；`repository.directory` 用于 monorepo 子包。

冒烟（不发布）：

```bash
npm run check
npm pack --dry-run --json
tmp="$(mktemp -d)"
tarball="$(npm pack --silent --pack-destination "$tmp")"
mkdir -p "$tmp/app"
npm install --prefix "$tmp/app" --ignore-scripts "$tmp/$tarball"
"$tmp/app/node_modules/.bin/<cli>" --help
```

检查 tarball 内容与体积、是否遗漏 LICENSE/README/dist、是否包含敏感/不必要文件，真实安装后至少跑 `--version`/`--help` 或核心导入冒烟。测试结束清理临时目录。

## 2. 更新日志与版本说明（默认强制）

### 2.1 格式与日常维护

把 [templates/CHANGELOG.md](../templates/CHANGELOG.md) 复制到仓库根目录作为 `CHANGELOG.md`。采用 Keep a Changelog 结构与 SemVer 版本号：

- 顶部始终保留空的或正在积累的 `## [Unreleased]`。
- 每次用户可见的改动（新功能、行为变化、修复、废弃/移除、安全修复）在同一个提交或 PR 中写入 `[Unreleased]` 的对应分类：`### Added` / `### Changed` / `### Deprecated` / `### Removed` / `### Fixed` / `### Security`。没有内容的分类不要保留空标题。
- 面向使用者描述变更与影响，不粘贴内部重构流水账；可附 issue/PR 链接。无用户可见变化的纯内部维护不强行编造条目。
- 发版时把 `[Unreleased]` 中准备发布的条目移到顶部新的版本段落，标题格式严格为 `## [x.y.z] - YYYY-MM-DD`（例如 `## [1.2.0] - 2026-12-30`；也接受 `[v1.2.0]` 与 `1.2.0-beta.1` 这类版本号），并在其上方重新保留一个空的 `## [Unreleased]`。
- 可选在文件末尾维护 compare/link reference（`[Unreleased]: https://...`）。提取 notes 时会在下一个二级标题或链接引用定义处停止，不会把它们带入 Release 正文。

### 2.2 发布前门禁脚本

把 [templates/scripts/release-changelog.mjs](../templates/scripts/release-changelog.mjs) 复制到项目的 `scripts/release-changelog.mjs`。脚本相对自身定位仓库根目录的 `CHANGELOG.md`，支持：

```bash
# 用 package.json#version，或不传参数时默认读取它；也可以显式传入版本/tag
node scripts/release-changelog.mjs check
node scripts/release-changelog.mjs check "v1.2.0"

# 仅向 stdout 输出对应版本段落正文，供 Release notes 使用；错误写到 stderr 并以非零退出
node scripts/release-changelog.mjs notes "v1.2.0" > release-notes.md
```

`check` 会校验：

1. 是否存在唯一的 `## [x.y.z] - YYYY-MM-DD` 段落（按去掉前缀 `v` 的版本精确匹配）；缺失或重复即失败。
2. 日期是否为真实存在的 `YYYY-MM-DD` 日历日期。
3. 去掉 HTML 注释、子标题与分隔线后是否仍有实际内容；只有空分类标题不算完成更新日志。

脚本不会自动生成或修改 CHANGELOG。**必须先在本地补齐并跑过 `check`，再打 tag 发布**；不要通过删除校验步骤、加 `|| true` 或改成非阻塞来绕过门禁。monorepo 多包默认没有每个子包各一份日志的约定：要么在根日志按包名分节并同步调整脚本，要么调整脚本读取路径并按发布包分别校验。

## 3. 首次发布（bootstrap）

Trusted Publisher 只能在 npm 上已有该包后配置，所以**第一个版本**需要一次已认证维护者发布：

1. 在干净的 main、`npm run check` 全绿、`node scripts/release-changelog.mjs check` 通过、`npm pack --dry-run` 检查通过后，由维护者在本机交互登录 npm（`npm login`；让用户在终端自行输入凭据，不要索要/记录密码或验证码），`npm whoami` 确认身份与 registry 正确。
2. 发布首个版本：`npm publish --access public`（scoped 包；普通公共包按配置）。这一步正常没有 OIDC provenance，是建立包实体的 bootstrap；仍应把首个版本写入 `CHANGELOG.md` 并提交。
3. 在 npm 包页面 Settings → Publishing access / Trusted Publisher 添加 GitHub Actions：
   - Organization or user：GitHub owner
   - Repository：仓库名
   - Workflow filename：`publish-npm.yml`（与仓库 `.github/workflows/` 下文件名完全一致，只写文件名）
   - Environment name：`release`（与模板 `publish` job 的 `environment: release` 完全一致）
4. 在 GitHub 仓库 Settings → Environments 创建并配置 `release`：至少建议在 Deployment branches and tags 中只允许匹配 `v*` 的 tag；需要人工把关时添加 Required reviewers（发布 job 会停在等待审批，批准后才继续）。首次推 tag 时 GitHub 也会自动创建同名未保护环境，但应在正式发布前补齐规则。
5. 不把首次发布的本地 npm token 拷到 GitHub Secrets 或 Environment secrets；如果不得不使用临时 automation token 做 bootstrap，结束后按用户授权吊销，不在仓库/文档/日志留下值。
6. 如果 npm 页面提供 `npm trust github` CLI（较新 npm 才有该子命令），也可以按当前 `npm trust --help` 配置，但要核对 repository/file/environment（`--env release`）；不要假设旧 npm 一定有该命令。

## 4. 自动发布 workflow

从模板复制三个文件到项目对应位置：

- [templates/workflows/publish-npm.yml](../templates/workflows/publish-npm.yml) → `.github/workflows/publish-npm.yml`
- [templates/scripts/release-changelog.mjs](../templates/scripts/release-changelog.mjs) → `scripts/release-changelog.mjs`
- [templates/CHANGELOG.md](../templates/CHANGELOG.md) → `CHANGELOG.md`（若项目已有日志则沿用其格式并对齐校验脚本）

关键点：

```yaml
on:
  push:
    tags: ['v*']

permissions:
  contents: read
  id-token: write

jobs:
  publish:
    environment: release
    # ...
```

- job 在 GitHub 托管 runner（如 `ubuntu-latest`）运行；workflow 文件位于仓库顶层 `.github/workflows/`，不要用可复用 workflow/动态生成替代，否则 OIDC 身份不匹配。
- `publish` job 的 `environment: release` 同时用于 GitHub 部署保护和 npm OIDC 的 environment 匹配。在仓库 Settings → Environments 给 `release` 配置 Deployment branches and tags（如只允许 `v*` tag）与需要的 Required reviewers；若开启了 Required reviewers，运行会等待被指定的人审批，这是正常暂停而不是卡死。环境本身不等于审批，不配置保护规则时只是同名部署环境。
- **已有项目升级模板**：先创建并保护 GitHub Environment `release`，同步把 npm Trusted Publisher 的 Environment name 改为 `release`，再启用带 `environment: release` 的 workflow；漏改任意一边会导致 OIDC 校验失败（常见 `E401`/`ENEEDAUTH`）。反过来，如果项目故意不使用 GitHub Environment，则必须同时删掉 workflow 的 `environment` 并让 npm 的 Environment name 留空，不能只改一边。
- `publish` job 先 checkout，setup-node（默认 Node 24，带 npm cache）；`npm ci --ignore-scripts --no-audit --no-fund`（按项目依赖决定是否忽略脚本）；`npm run check`；校验 tag 与 `package.json#version` 相等；执行 `node scripts/release-changelog.mjs check "$GITHUB_REF_NAME"`；最后 `npm publish --provenance --access public`。
- **CHANGELOG 门禁在 `npm publish` 之前执行，是阻塞的**：目标版本段落缺失/为空等会直接使 `publish` job 失败，npm 不会发布该版本。标签版本号与 `package.json` 不一致也照旧阻止发布。补写日志或修版本后重新验证，再走正常发版流程，不要绕过校验强推。
- 只发 tag：分支 push 不应触发 publish；不要同时保留一个 `workflow_dispatch` 在任意分支可直接发布（除非明确加了版本/权限保护）。若团队需要手动重跑，在 Actions 里对失败 run 点 “Re-run jobs”，而不是让 main 上的 dispatch 直接 publish 同版本。
- 权限最小化：`publish` job 只需 `contents: read` 与 `id-token: write`，不引用 `NPM_TOKEN`，不需要 `packages: write`。只有独立的 `github-release` job 需要 `contents: write`，不要把它加到 `publish` job 或凭据上。
- 若选择 npm provenance，公开仓库 + GitHub Actions 公共包会自动生成；不要用 `--no-provenance` 绕过预期行为。

### 4.1 默认非阻塞 GitHub Release（说明来自 CHANGELOG）

模板在 `publish` job 成功之后附带 `github-release` job，默认尝试为刚发布的 tag 创建 GitHub Release：

- `needs: publish`：只有 npm 发布 job 成功后才执行；npm 发布失败（包括 CHANGELOG 门禁失败）时不创建 Release。
- job 级 `permissions` 只授予 `contents: write`，覆盖顶层权限，不继承 `id-token: write`；不要给 `publish` job 增加写 `contents` 或 `packages` 的权限。
- `continue-on-error: true`：Release 创建失败（API 暂时异常、Actions token 权限策略限制等）不使 workflow 失败，也不影响 npm 发布结果。注意它只让 **Release job 非阻塞**，不会让 CHANGELOG 门禁或 npm publish 变成非阻塞。
- job 内先 `actions/checkout@v4`（`persist-credentials: false`），再执行 `node scripts/release-changelog.mjs notes "$TAG" > "$RUNNER_TEMP/release-notes.md"`，从本次已通过门禁的同一个 CHANGELOG.md 中提取正文。
- 脚本先执行 `gh release view "$TAG" --repo "$GITHUB_REPOSITORY"`；已有 Release 时跳过，避免重复创建。
- 不存在时执行 `gh release create "$TAG" --repo "$GITHUB_REPOSITORY" --verify-tag --title "$TAG" --notes-file "$RUNNER_TEMP/release-notes.md"`；tag 去掉 `v` 后含 `-`（如 `v1.2.3-beta.1`）会自动添加 `--prerelease`。
- 默认使用 CHANGELOG 的版本段落而不是 `--generate-notes`，确保发布说明是人工整理的用户可读内容，不受 PR 标题或提交粒度遗漏影响；不附带构建产物，npm 仍是消费者的分发入口。已有 Release 自动化时优先复用，并保持失败不阻塞 npm 发布；若现有自动化只生成自动 notes，应改为读取本版本 CHANGELOG 段落。

Release 失败时查看该 run 中 `github-release` job 的 `Prepare release notes from CHANGELOG` 与 `Create GitHub Release` 步骤日志，确认是 notes 提取、Actions 权限策略、Release 已存在但不可用、API 暂时异常还是其他原因。优先手动补建，不要重跑会再次执行 `npm publish` 的 job，也不要重推同版本 tag：

```bash
TAG="vX.Y.Z"
gh release view "$TAG" --repo "<owner>/<repo>" \
  --json tagName,isPrerelease,isDraft,url,body
# 确认不存在后再补建；预发布版本追加 --prerelease
node scripts/release-changelog.mjs notes "$TAG" > release-notes.md
gh release create "$TAG" --repo "<owner>/<repo>" \
  --verify-tag --title "$TAG" --notes-file release-notes.md
```

## 5. 后续发版 SOP

1. 确认工作区干净、在最新 `main`；确认本次版本类型（fix → patch、feature → minor、breaking → major）。
2. **整理更新日志（必须）**：检查 `CHANGELOG.md` 顶部 `[Unreleased]` 的累积内容，把本次要发布的条目归档到新的 `## [X.Y.Z] - YYYY-MM-DD` 段落（日期用实际发布日期），并在其上方保留新的空 `[Unreleased]`。只保留有内容的分类标题；若发现漏记，先补全用户可见变化再继续。不能只依赖提交/PR 标题，也不要把这一步留到发布之后。
3. 更新版本：`npm version patch --no-git-tag-version`（或手动改 `package.json` 并同步 `package-lock.json` 的根/包 version；scoped workspace 用对应命令）。版本更新通常和本次改动一起提交，也可单独 release 提交，按仓库惯例；tag 必须打在包含最终版本号、完整改动与对应 CHANGELOG 段落的提交上。
4. 搜索并更新文档/README 中写死的版本示例、docs 动态读取的版本；不要漏掉 lockfile。
5. 本地验证：`npm run check`、`node scripts/release-changelog.mjs check`（此前已 bump 版本会自动比对 `package.json#version`；也可显式传 `"vX.Y.Z"`）、`npm pack --dry-run --json`、必要时 `git diff --check`，确认无未提交改动且 CHANGELOG 门禁通过。
6. 提交：`git add -A && git commit -m "chore(release): vX.Y.Z"`（按仓库提交风格），确认 CHANGELOG.md 已包含在提交中。
7. 打 annotated tag：`git tag -a vX.Y.Z -m "vX.Y.Z"`；确认 `git show --stat vX.Y.Z` 指向预期提交，且 `git tag --list 'vX.Y.Z'` 不重复。
8. 推送：`git push origin main`，然后 `git push origin vX.Y.Z`。只推 tag 前确保 main 已包含它，避免引用的提交不可达/CI 不一致。
9. 观察 workflow：`gh run list --workflow publish-npm.yml --limit 3`，`gh run watch <id> --exit-status` 或 `gh run view <id> --log-failed`。若 `release` 环境配置了 Required reviewers，需在 Actions 界面批准部署后再继续等待。npm 发布失败先读日志（OIDC 环境配置不一致/版本已存在/检查或 CHANGELOG 门禁失败/权限不足），不要重复推同一个 tag 或重用已发布版本。npm 发布成功后继续检查 `github-release` job；即使 workflow 结论为成功，Release job 仍可能因非阻塞设置而失败，不能把 workflow 绿灯直接当作 Release 已创建。
10. 验证发布：`npm view <pkg> version dist-tags time --json --prefer-online`；检查预期的 `latest`/dist-tag 与版本，必要时 `npm view <pkg>@<version> dist.integrity dist.tarball`；在临时目录真实 `npm install <pkg>@<version> --ignore-scripts` 并运行核心命令；公共包可查 provenance（npm 页面或 `npm audit signatures`）。npm OIDC 发布有可能进入 `staging`/处理队列，registry 延后数分钟才可见；若 workflow 显示成功但 view 404，等待并轮询，不要立刻判定失败重发。
11. 读回 GitHub Release：`gh release view "vX.Y.Z" --repo "<owner>/<repo>" --json tagName,isPrerelease,isDraft,url,body`，确认 tag 正确、预发布标记正确，且正文来自 `CHANGELOG.md` 的 `X.Y.Z` 段落（不是自动生成的一串提交标题）。若缺失或错误，按“默认非阻塞 GitHub Release”一节单独补建或修正，不能因此重发 npm。
12. 记录并汇报 commit、tag、workflow run URL、npm 版本/链接、GitHub Release URL（或失败补建项）、验证证据。

## 6. 预发布、多包与常见错误

- **CHANGELOG 门禁失败**：日志会指出缺失版本段落、重复段落、日期非法或段落为空。`publish` job 此时尚未执行 `npm publish`。在本地修改 `CHANGELOG.md`（必要时先 bump 版本）并跑通 `node scripts/release-changelog.mjs check` 与本项目检查，提交后再发新 tag；若失败 tag 尚未发布任何版本且团队允许重写该 tag，可删除本地/远端失败 tag 后在修正提交上重建触发新 run，否则用新的 patch/minor 版本。不要在 workflow 里删除或绕过校验。
- **预发布**：`1.0.0-beta.1` 不能用默认 `latest`。需要 `npm publish --tag next --provenance --access public`（workflow 可检测版本含 `-` 自动选 tag 或增加受保护的输入）。先确认 dist-tag 不覆盖稳定版 `latest`。模板中的 GitHub Release job 会按 tag 里的 `-` 自动添加 `--prerelease`，但 npm dist-tag 仍要按本段调整；对应 `[1.0.0-beta.1]` 段落同样必须存在。
- **Monorepo 多包**：每个包有自己的 Trusted Publisher 配置（仓库 + workflow 文件 + environment `release`）；tag 规范（如 `pkg-name@1.2.3` 或 `v1.2.3` 配合路径）与 workflow 需同步设计，避免一次 tag 误发所有包。模板默认单包和根 CHANGELOG.md；多包时拆分发布 job/矩阵、为每个包提供对应版本段落或各自 CHANGELOG，并逐包验证。
- **`EOTP`/`E401`/`ENEEDAUTH`**：自动 job 出现多半是 Trusted Publisher 未配置/不匹配或 npm CLI 太旧；检查 OIDC 权限、仓库名大小写/owner、workflow 文件名、GitHub Environment 名与 npm Environment name 是否都是 `release`。不要把 token 加到 secrets 来“先绕过”。若项目本来就不打算用 Environment，则 workflow 不声明 environment 且 npm 留空，两边保持一致。
- **publish job 长时间停在 Waiting for approval**：`release` 环境配置了 Required reviewers，到 Actions 中由被指定人员批准；若不需要人工审批，调整环境的保护规则。审批通过前不会执行发布步骤。
- **`EPUBLISHCONFLICT` / version already exists**：npm 版本不可覆盖，bump 后新 tag；不要删已有 dist-tag 或重发。
- **provenance 缺失**：确认公共包、公共源仓库、GitHub 托管 runner、workflow 具有 `id-token: write` 且实际执行了 `npm publish --provenance`；私有源仓库 npm 明确不提供 provenance。
- **首次 bootstrap 后后续仍失败**：逐字核对 workflow 文件名（含 `.yml`）、GitHub Environment `release` 是否在 publish job 上、npm Trusted Publisher 的 Environment name 是否也是 `release`、GitHub owner/repo；npm 保存配置时不一定提前验证所有字段。
- **GitHub Release 创建失败或正文来自自动提交列表**：workflow 仍为成功是默认非阻塞行为。查看 `github-release` job 日志，确认 Actions 的 `GITHUB_TOKEN` 是否允许写 `contents`、tag 是否存在、仓库规则是否限制 Release、notes 是否由 `release-changelog.mjs notes` 生成并通过 `--notes-file` 传入。用上文命令手动补建或修正并读回；不要为了补 Release 重跑 `publish` job 或重推同版本 tag。
- **发布后包内容不对**：`files`/`npmignore`/prepack/build 输出问题；`npm pack --dry-run --json` 看实际清单，修复后必须新版本发布。

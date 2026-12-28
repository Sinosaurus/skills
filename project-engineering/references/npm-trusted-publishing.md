# npm Trusted Publishing 与发版

参考：

- npm 官方说明：https://docs.npmjs.com/trusted-publishers/
- npm trusted publishing GA 公告：https://github.blog/changelog/2025-07-31-npm-trusted-publishing-with-oidc-is-generally-available/
- GitHub CLI 手动：https://cli.github.com/manual/gh_release_create

## 0. 适用条件与原则

默认面向**公共 npm 包 + 公共 GitHub 仓库**。Trusted Publishing 用 GitHub Actions OIDC 让 npm 信任指定仓库/工作流，不再保存长期 `NPM_TOKEN`。要求 npm CLI ≥ 11.5.1（Node 24 自带的新版 npm 通常满足；用 `npm --version` 确认，不足时升级 CLI）。私有源仓库发布时 provenance 不可用，私有 scope/组织权限也需按 npm 当前规则确认，不要想当然配置。

发版原则：

- 本地只做检查、改版本、提交、打 tag、推送；由 tag 触发的 GitHub Actions 从干净 checkout 重新安装、重新检查、构建并发布。
- tag 与 `package.json#version` 必须一致；Trusted Publisher 的仓库、workflow 文件名、环境名必须与真实 workflow 匹配。
- 不提交 token；不使用 npm 用户级 token 作为常规自动发布方式。
- 不覆盖已发布版本；已存在的版本改代码后必须 bump 最新 patch/minor/major。
- 本地通过不是发布完成；以 npm registry 出现目标版本、workflow 成功和真实安装为准。
- npm 发布成功后默认尝试创建 GitHub Release，作为可读的版本说明页；这不是 npm 发布的必要步骤。Release 失败不阻塞 npm 发布结论，不回滚、不重复发布已成功版本，需要时单独补建。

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

## 2. 首次发布（bootstrap）

Trusted Publisher 只能在 npm 上已有该包后配置，所以**第一个版本**需要一次已认证维护者发布：

1. 在干净的 main、`npm run check` 全绿、`npm pack --dry-run` 检查通过后，由维护者在本机交互登录 npm（`npm login`；让用户在终端自行输入凭据，不要索要/记录密码或验证码），`npm whoami` 确认身份与 registry 正确。
2. 发布首个版本：`npm publish --access public`（scoped 包；普通公共包按配置）。这一步正常没有 OIDC provenance，是建立包实体的 bootstrap。
3. 在 npm 包页面 Settings → Publishing access / Trusted Publisher 添加 GitHub Actions：
   - Organization or user：GitHub owner
   - Repository：仓库名
   - Workflow filename：`publish-npm.yml`（与仓库 `.github/workflows/` 下文件名完全一致，只写文件名）
   - Environment name：留空，除非 workflow 的发布 job 真正声明并使用同名 GitHub Environment
4. 不把首次发布的本地 npm token 拷到 GitHub Secrets；如果不得不使用临时 automation token 做 bootstrap，结束后按用户授权吊销，不在仓库/文档/日志留下值。
5. 如果 npm 页面提供 `npm trust github` CLI（较新 npm 才有该子命令），也可以按当前 `npm trust --help` 配置，但要核对 repository/file/environment；不要假设旧 npm 一定有该命令。

## 3. 自动发布 workflow

复制 [templates/workflows/publish-npm.yml](../templates/workflows/publish-npm.yml) 为 `.github/workflows/publish-npm.yml`。关键点：

```yaml
on:
  push:
    tags: ['v*']

permissions:
  contents: read
  id-token: write
```

- job 在 GitHub 托管 runner（如 `ubuntu-latest`）运行；workflow 文件位于仓库顶层 `.github/workflows/`，不要用可复用 workflow/动态生成替代，否则 OIDC 身份不匹配。
- `publish` job 先 checkout，setup-node（默认 Node 24，带 npm cache）；`npm ci --ignore-scripts --no-audit --no-fund`（按项目依赖决定是否忽略脚本）；`npm run check`；校验 tag 与 version 相等；最后 `npm publish --provenance --access public`。
- 只发 tag：分支 push 不应触发 publish；不要同时保留一个 `workflow_dispatch` 在任意分支可直接发布（除非明确加了版本/权限保护）。若团队需要手动重跑，在 Actions 里对失败 run 点 “Re-run jobs”，而不是让 main 上的 dispatch 直接 publish 同版本。
- 权限最小化：`publish` job 只需 `contents: read` 与 `id-token: write`，不引用 `NPM_TOKEN`，不需要 `packages: write`。只有独立的 `github-release` job 需要 `contents: write`，不要把它加到 `publish` job 或凭据上。
- 若选择 npm provenance，公开仓库 + GitHub Actions 公共包会自动生成；不要用 `--no-provenance` 绕过预期行为。

### 默认非阻塞 GitHub Release

模板在 `publish` job 成功之后附带 `github-release` job，默认尝试为刚发布的 tag 创建 GitHub Release：

- `needs: publish`：只有 npm 发布 job 成功后才执行；npm 发布失败时不创建 Release。
- job 级 `permissions` 只授予 `contents: write`，覆盖顶层权限，不继承 `id-token: write`；不要给 `publish` job 增加写 `contents` 或 `packages` 的权限。
- `continue-on-error: true`：Release 创建失败（API 暂时异常、Actions token 权限策略限制等）不使 workflow 失败，也不影响 npm 发布结果。
- 脚本先执行 `gh release view "$TAG" --repo "$GITHUB_REPOSITORY"`；已有 Release 时跳过，避免重复创建。
- 不存在时执行 `gh release create "$TAG" --repo "$GITHUB_REPOSITORY" --verify-tag --title "$TAG" --generate-notes`；tag 去掉 `v` 后含 `-`（如 `v1.2.3-beta.1`）会自动添加 `--prerelease`。
- 默认生成说明型 Release，不附带构建产物；npm 仍是消费者的分发入口。有 CHANGELOG 惯例时，可按项目约定用对应版本段落生成 `--notes-file` 替代自动 notes；已有 Release 自动化时直接复用，并保持失败不阻塞。

Release 失败时查看该 run 中 `github-release` job 的 `Create GitHub Release` 步骤日志，确认是 Actions 权限策略、Release 已存在但不可用、API 暂时异常还是其他原因。优先手动补建，不要重跑会再次执行 `npm publish` 的 job，也不要重推同版本 tag：

```bash
TAG="vX.Y.Z"
gh release view "$TAG" --repo "<owner>/<repo>" \
  --json tagName,isPrerelease,isDraft,url
# 确认不存在后再补建；预发布版本追加 --prerelease
gh release create "$TAG" --repo "<owner>/<repo>" \
  --verify-tag --title "$TAG" --generate-notes
```

## 4. 后续发版 SOP

1. 确认工作区干净、在最新 `main`；确认本次版本类型（fix → patch、feature → minor、breaking → major）。
2. 更新版本：`npm version patch --no-git-tag-version`（或手动改 `package.json` 并同步 `package-lock.json` 的根/包 version；scoped workspace 用对应命令）。版本更新通常和本次改动一起提交，也可单独 release 提交，按仓库惯例；tag 必须打在包含最终版本号与完整改动的提交上。
3. 搜索并更新文档/README 中写死的版本示例、docs 动态读取的版本、CHANGELOG（若有）；不要漏掉 lockfile。
4. 本地验证：`npm run check`、`npm pack --dry-run --json`、必要时 `git diff --check`，确认无未提交改动。
5. 提交：`git add -A && git commit -m "chore(release): vX.Y.Z"`（按仓库提交风格）。
6. 打 annotated tag：`git tag -a vX.Y.Z -m "vX.Y.Z"`；确认 `git show --stat vX.Y.Z` 指向预期提交，且 `git tag --list 'vX.Y.Z'` 不重复。
7. 推送：`git push origin main`，然后 `git push origin vX.Y.Z`。只推 tag 前确保 main 已包含它，避免引用的提交不可达/CI 不一致。
8. 观察 workflow：`gh run list --workflow publish-npm.yml --limit 3`，`gh run watch <id> --exit-status` 或 `gh run view <id> --log-failed`。npm 发布失败先读日志（OIDC 配置不一致/版本已存在/检查失败/权限不足），不要重复推同一个 tag 或重用已发布版本。npm 发布成功后继续检查 `github-release` job；即使 workflow 结论为成功，Release job 仍可能因非阻塞设置而失败，不能把 workflow 绿灯直接当作 Release 已创建。
9. 验证发布：`npm view <pkg> version dist-tags time --json --prefer-online`；检查预期的 `latest`/dist-tag 与版本，必要时 `npm view <pkg>@<version> dist.integrity dist.tarball`；在临时目录真实 `npm install <pkg>@<version> --ignore-scripts` 并运行核心命令；公共包可查 provenance（npm 页面或 `npm audit signatures`）。npm OIDC 发布有可能进入 `staging`/处理队列，registry 延后数分钟才可见；若 workflow 显示成功但 view 404，等待并轮询，不要立刻判定失败重发。
10. 读回 GitHub Release：`gh release view "vX.Y.Z" --repo "<owner>/<repo>" --json tagName,isPrerelease,isDraft,url`，确认 tag 正确、说明已生成、预发布标记正确。若缺失或错误，按“默认非阻塞 GitHub Release”一节单独补建或修正，不能因此重发 npm。
11. 记录并汇报 commit、tag、workflow run URL、npm 版本/链接、GitHub Release URL（或失败补建项）、验证证据。

## 5. 预发布、多包与常见错误

- **预发布**：`1.0.0-beta.1` 不能用默认 `latest`。需要 `npm publish --tag next --provenance --access public`（workflow 可检测版本含 `-` 自动选 tag 或增加受保护的输入）。先确认 dist-tag 不覆盖稳定版 `latest`。模板中的 GitHub Release job 会按 tag 里的 `-` 自动添加 `--prerelease`，但 npm dist-tag 仍要按本段调整。
- **Monorepo 多包**：每个包有自己的 Trusted Publisher 配置（仓库 + workflow 文件 + environment）；tag 规范（如 `pkg-name@1.2.3` 或 `v1.2.3` 配合路径）与 workflow 需同步设计，避免一次 tag 误发所有包。模板默认单包；多包时拆分发布 job/矩阵并逐包验证。
- **`EOTP`/`E401`/`ENEEDAUTH`**：自动 job 出现多半是 Trusted Publisher 未配置/不匹配或 npm CLI 太旧；检查 OIDC 权限、仓库名大小写/owner、workflow 文件名、environment。不要把 token 加到 secrets 来“先绕过”。
- **`EPUBLISHCONFLICT` / version already exists**：npm 版本不可覆盖，bump 后新 tag；不要删已有 dist-tag 或重发。
- **provenance 缺失**：确认公共包、公共源仓库、GitHub 托管 runner、workflow 具有 `id-token: write` 且实际执行了 `npm publish --provenance`；私有源仓库 npm 明确不提供 provenance。
- **首次 bootstrap 后后续仍失败**：逐字核对 workflow 文件名（含 `.yml`）、environment、GitHub owner/repo；npm 保存配置时不一定提前验证所有字段。
- **GitHub Release 创建失败**：workflow 仍为成功是默认非阻塞行为。查看 `github-release` job 日志，确认 Actions 的 `GITHUB_TOKEN` 是否允许写 `contents`、tag 是否存在、仓库规则是否限制 Release；用上文命令手动补建并读回。不要为了补 Release 重跑 `publish` job 或重推同版本 tag。
- **发布后包内容不对**：`files`/`npmignore`/prepack/build 输出问题；`npm pack --dry-run --json` 看实际清单，修复后必须新版本发布。

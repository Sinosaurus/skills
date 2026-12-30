# Skills

[English](./README.md) | 简体中文

由 Sinosaurus 维护的可复用 DeepSeek Harness skill 集合。每个 skill 是一个独立目录，包含 `SKILL.md` 及配套的参考文档或模板。

## 可用 skill

| Skill | 用途 |
| --- | --- |
| [project-engineering](./project-engineering/SKILL.md) | 项目工程化与开源发布标准流程：TypeScript 工具链、测试、本地钩子、GitHub Actions CI、基于 `vitepress-theme-nova` 的文档站与 GitHub Pages、双语 README 与 GitHub About、npm 发布前强制校验 CHANGELOG 版本段落、通过 `release` GitHub Environment 使用 npm Trusted Publishing 的 tag 自动发版，以及发布成功后默认非阻塞创建以该 CHANGELOG 段落为说明的 GitHub Release。 |

## 使用方式

先把本仓库克隆到 skills 目录之外，再按需将 skill 软链接或复制到 `~/.dsh/skills/`。

```bash
git clone https://github.com/Sinosaurus/skills.git ~/.dsh/skill-repos/skills
mkdir -p ~/.dsh/skills
ln -s ~/.dsh/skill-repos/skills/project-engineering ~/.dsh/skills/project-engineering
```

如果不想使用软链接，也可以直接复制 skill 目录：

```bash
cp -R ~/.dsh/skill-repos/skills/project-engineering ~/.dsh/skills/project-engineering
```

重启或重新加载 DSH 会话后，skill 会出现在可用列表中，可通过 `skill` 工具加载，也可以直接按名称请求使用。

示例提示词：

```text
用 project-engineering 帮我初始化这个项目的工程化配置、文档站、README 和 npm 发布流程。
```

通过软链接安装时，更新 skill：

```bash
git -C ~/.dsh/skill-repos/skills pull --ff-only
```

## 新增 skill

在仓库顶层新建独立目录，并在其中放置带 `name`、`description`、`whenToUse` frontmatter 的 `SKILL.md`。较长的参考文档和可复用模板放在该 skill 自己的目录中，并同步更新上方列表。

完整示例见 [project-engineering/SKILL.md](./project-engineering/SKILL.md)。

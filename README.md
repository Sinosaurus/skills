# Skills

English | [简体中文](./README.zh-CN.md)

Reusable DeepSeek Harness skills maintained by Sinosaurus. Each skill is a self-contained directory with a `SKILL.md` and its supporting references or templates.

## Available skills

| Skill | What it covers |
| --- | --- |
| [project-engineering](./project-engineering/SKILL.md) | Project engineering and open-source release workflow: TypeScript tooling, tests, local hooks, GitHub Actions CI, a VitePress documentation site with `vitepress-theme-nova`, GitHub Pages, bilingual README and GitHub About, a required CHANGELOG entry before npm publication, npm Trusted Publishing through the `release` GitHub Environment with tag-triggered releases, and a non-blocking GitHub Release whose notes come from the CHANGELOG entry after successful npm publication. |

## Usage

Install this repository outside the skills directory, then link or copy each skill you need into `~/.dsh/skills/`.

```bash
git clone https://github.com/Sinosaurus/skills.git ~/.dsh/skill-repos/skills
mkdir -p ~/.dsh/skills
ln -s ~/.dsh/skill-repos/skills/project-engineering ~/.dsh/skills/project-engineering
```

Alternatively, copy a skill directory instead of creating a symlink:

```bash
cp -R ~/.dsh/skill-repos/skills/project-engineering ~/.dsh/skills/project-engineering
```

Restart or reload your DSH session so the skill catalog is refreshed. The skill is then available in the `skill` tool and can be requested by name.

Example prompt:

```text
Use project-engineering to initialize this project's engineering setup, documentation site, README, and npm release workflow.
```

To update skills installed via symlink:

```bash
git -C ~/.dsh/skill-repos/skills pull --ff-only
```

## Adding a skill

Create a new top-level directory containing `SKILL.md` with `name`, `description`, and `whenToUse` frontmatter. Keep long references and reusable templates inside that skill's directory, and add the skill to the table above.

See [project-engineering/SKILL.md](./project-engineering/SKILL.md) for a complete example.

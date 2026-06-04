# Skills

[![skills.sh](https://skills.sh/b/Weidow/skills)](https://skills.sh/Weidow/skills)
![Skills](https://img.shields.io/badge/skills-3-blue)

Personal skills collection for Claude Code. Each skill is a self-contained folder with a `SKILL.md` file that teaches Claude a specific workflow, pattern, or rhetorical style.

## Install

```bash
npx skills add https://github.com/Weidows/skills
```

## What is this?

Skills are reusable capabilities for AI agents. They provide procedural knowledge that helps Claude accomplish specific tasks more effectively — like enforcing a GitHub Project workflow before writing code, or generating bureaucratic rhetoric that says nothing while sounding profound.

This repository contains my personal skills, tailored for my development habits and sense of humor. Each skill includes:

- `SKILL.md` — Main reference with frontmatter, patterns, and common mistakes
- `example.md` — Test scenarios with expected and wrong responses (for some skills)
- `supporting-file.*` — Auxiliary files if needed

## Skills

| Skill | Description |
|-------|-------------|
| [github-project-workflow](skills/github-project-workflow) | Issue-first workflow for GitHub Projects. Create Issue before writing code, link to Project board, reference in commits. 编码前先创建 GitHub Issue 并关联到 Project 看板，用 Issue 跟踪任务范围和验收标准。 |
| [gwy-like-bullshit](skills/gwy-like-bullshit) | Deflect questions with bureaucratic rhetoric. Pivot, collective shield, progressive vagueness, martyrdom, buck pass. 用体制话术绕弯子、踢皮球、打太极，说得越多承诺越少。 |
| [scoop-management](skills/scoop-management) | Command-line package manager for Windows. Install dev tools without admin prompts, manage versions via buckets. Windows 命令行包管理器，无需管理员权限，支持多版本切换和 bucket 扩展。 |

## Writing a New Skill

See the [official spec](https://agentskills.io) for requirements. Quick checklist:

- `name` in frontmatter: lowercase letters, numbers, hyphens only
- `description`: start with `Use when...`, describe triggering conditions (NOT what the skill does)
- Include keywords for searchability (error messages, symptoms, tool names)
- One excellent example beats many mediocre ones
- Test with subagents before deploying

## References

- [Agent Skills specification](https://agentskills.io)
- [What are skills?](https://support.claude.com/en/articles/12512176-what-are-skills)
- [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)

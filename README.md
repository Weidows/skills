# Skills

[![skills.sh](https://skills.sh/b/Weidow/skills)](https://skills.sh/Weidow/skills)
![Skills](https://img.shields.io/badge/skills-1-blue)

Personal skills collection for Claude Code, teaching repeatable workflows and enforcing development conventions.

For the Agent Skills specification, see [agentskills.io](https://agentskills.io).

## About This Repository

This repository contains custom skills tailored for personal development workflows. Each skill is self-contained in its own folder with a `SKILL.md` file containing instructions and metadata that Claude uses.

Skills here cover:
- **Project management** - GitHub Project integration and issue-first workflow
- More to be added...

## Skills

| Skill | Description |
|-------|-------------|
| [github-project-workflow](./skills/github-project-workflow) | Enforce Issue-first workflow with GitHub Project #2 integration |

## Usage

### Claude Code

Register this repository as a skill source:

```bash
/plugin marketplace add Weidow/skills
```

Then install specific skills via the marketplace, or reference them directly by name during conversations.

### Claude API

Use skills programmatically via the [Skills API](https://docs.claude.com/en/api/skills-guide).

## Creating a New Skill

Skills are simple to create - just a folder with a `SKILL.md` file containing YAML frontmatter and instructions.

### Directory Structure

```
skills/
  your-skill-name/
    SKILL.md              # Main reference (required)
    supporting-file.*     # Auxiliary files (optional)
```

### SKILL.md Template

```markdown
---
name: your-skill-name
description: Use when [specific triggering conditions and symptoms]
---

# Skill Name

## Overview
What is this? Core principle in 1-2 sentences.

## When to Use
- Applicable scenarios
- Scenarios to skip

## Core Pattern
Before/after comparison or step-by-step workflow

## Quick Reference
Table or bullets for common operations

## Common Mistakes
What goes wrong and how to fix
```

### Frontmatter Requirements

The YAML frontmatter requires only two fields:

- **`name`** - A unique identifier (lowercase letters, numbers, hyphens only)
- **`description`** - Start with `Use when...`, describe triggering conditions (NOT what the skill does)

### Best Practices

- **Description = trigger, not summary** - Write `Use when tests have race conditions` not `Use this skill to fix flaky tests`
- **Include keywords** - Error messages, symptoms, tool names for searchability
- **One excellent example beats many mediocre ones** - Don't implement in multiple languages
- **Keep it concise** - Frequently loaded skills should be under 200 words
- **Test before deploying** - Use subagents to verify the skill works as intended

## References

- [What are skills?](https://support.claude.com/en/articles/12512176-what-are-skills)
- [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Agent Skills specification](https://agentskills.io)

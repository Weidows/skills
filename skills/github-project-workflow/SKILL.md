---
name: github-project-workflow
description: Use when receiving task requests involving TODOs, bug fixes, feature planning, or any non-trivial work that should be tracked in a GitHub Project board
---

# GitHub Project Workflow

## Overview

Enforce a strict "Issue-first" workflow: every non-trivial task must have a GitHub Issue created and linked to Project #2 before any code is written. The Issue serves as the single source of truth for scope, acceptance criteria, and tracking.

**Core principle:** No Issue, no code.

## When to Use

**Always use when:**
- User requests a new feature or enhancement
- User reports a bug
- User asks for TODO items or task planning
- Any work that takes more than a few minutes

**Skip when:**
- One-line fixes or trivial changes (typo, formatting)
- Purely conversational questions with no implementation
- The project has no remote repository

## Core Workflow

### Step 1: Create Issue (BEFORE writing code)

```bash
# Check if repo has a remote
gh repo view --json url

# Create Issue with structured template
gh issue create \
  --title "[Feature] Brief description" \
  --body "$(cat <<'EOF'
## 实现目标

一句话说明要做什么

## 实现内容

- [ ] 子任务1
- [ ] 子任务2

## 验收标准

- [ ] 标准1
- [ ] 标准2
EOF
)" \
  --label "enhancement"
```

**Issue title format:**
- `[Phase X] Feature name` for phased work
- `[Feature] Feature name` for standalone features
- `[Bug] Brief description` for bug fixes

**Required sections in body:**
1. `## 实现目标` - What and why
2. `## 实现内容` - Implementation plan with checkboxes
3. `## 验收标准` - Definition of done with checkboxes

**Labels:**

| Label | Use for |
|-------|---------|
| `enhancement` | New features, improvements |
| `bug` | Bug fixes |
| `question` | Questions or clarifications |
| `documentation` | Documentation changes |

### Step 2: Link to Project #2

```bash
gh project item-add 2 --owner @me --url "{issue_url}"
```

### Step 3: Update Status to "In progress"

```bash
gh issue edit {issue_number} --repo {owner}/{repo} -f "Status=In progress"
```

### Step 4: Implement and Commit

Write code. Every commit must reference the Issue:

```bash
git commit -m "Add feature description Closes #12"
```

**Commit message keywords:**
- `Closes #N` / `Fixes #N` - Closes the Issue automatically
- `Refs #N` - References without closing

### Step 5: Close Issue (Done)

Closing the Issue automatically moves it to "Done" in Project #2.

## Quick Reference

| Task | Command |
|------|---------|
| Create issue | `gh issue create --title "..." --body "..." --label "enhancement"` |
| Link to Project #2 | `gh project item-add 2 --owner @me --url "{issue_url}"` |
| Mark In progress | `gh issue edit {N} -f "Status=In progress"` |
| Mark TODO | `gh issue edit {N} -f "Status=TODO"` |
| Reference in commit | `git commit -m "Description Closes #N"` |
| List issues | `gh issue list` |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Skipping Issue creation and coding directly | Stop. Create Issue first. Delete any code written without an Issue. |
| Forgetting to link to Project #2 | Always run `gh project item-add` after creating Issue |
| Issue body missing checkboxes | Always include `## 验收标准` with `- [ ]` checklist |
| Commit without Issue reference | Amend commit or ensure next commit references the Issue |
| Wrong label | Use `enhancement` for features, `bug` for fixes |
| Status not updated | Mark "In progress" when starting, close when done |

## Red Flags - STOP and Create Issue First

- User says "add this feature" and you start coding immediately
- "It's just a small change" - if it takes more than 2 minutes, create an Issue
- "I'll create the Issue later" - No. Issue first, always.
- Any work that doesn't have a corresponding Issue number

**All of these mean: Stop coding. Create Issue. Link to Project. Then continue.**

---
description: "Analyze changes, generate commit message, and push to feature branch"
tools: ['read', 'execute', 'todo']
---

# Commit and Push Changes

Follow the Git Workflow section in [copilot-instructions.md](../copilot-instructions.md) for branch naming and commit conventions.

## Branch Name

Branch: ${input:branch-name:Feature branch name (REQUIRED, e.g., feature/add-todo-api)}

If the branch name is blank or not provided, **stop and ask the user** for a branch name. Do not proceed without one.

**DO NOT** commit to `main` or any branch other than the one specified by the user.

## Workflow

### 1. Analyze Changes

```bash
git status
git diff --stat
git diff
```

Review the changes to understand what was modified.

### 2. Generate Commit Message

Create a descriptive commit message using **conventional commit format**:
- `feat:` for new features
- `fix:` for bug fixes
- `chore:` for maintenance tasks
- `docs:` for documentation changes

The message should clearly describe what changed and why.

### 3. Branch Setup

Check if the branch exists:
```bash
git branch --list <branch-name>
```

- If the branch **does not exist**: `git checkout -b <branch-name>`
- If the branch **exists**: `git checkout <branch-name>`

### 4. Stage, Commit, and Push

```bash
git add .
git commit -m "<generated-commit-message>"
git push origin <branch-name>
```

### 5. Confirm

Report the commit hash, branch name, and a summary of what was pushed.

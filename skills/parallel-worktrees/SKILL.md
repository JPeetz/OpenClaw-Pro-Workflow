---
name: parallel-worktrees
description: Create and manage git worktrees for parallel coding sessions with zero dead time. Use when blocked on tests, builds, or exploring multiple approaches.
version: 1.0.0
user-invocable: true
metadata:
  openclaw:
    requires:
      bins:
        - git
    emoji: "🌳"
---

# Parallel Worktrees

Git worktrees for parallel development with zero idle time.

## Trigger

Use when:
- Blocked waiting on tests or builds
- Want to work on multiple branches simultaneously
- Exploring multiple approaches to a problem
- Context switching between features
- Running CI while continuing development

## Core Concept

Git worktrees create isolated copies of your repository, each on a different branch. Work continues in parallel without switching contexts.

## Quick Commands

### List Active Worktrees
```bash
git worktree list
```

### Create New Worktree
```bash
# From existing branch
git worktree add ../project-feature feature-branch

# Create new branch
git worktree add -b new-feature ../project-new-feature main
```

### Remove Worktree
```bash
git worktree remove ../project-feature
```

### Clean Up Stale References
```bash
git worktree prune
```

## Workflow

### 1. Assess Current State
```bash
git worktree list
git status
```

### 2. Create Isolated Worktree
```bash
# Name convention: ../project-<purpose>
git worktree add ../myproject-bugfix bugfix-branch
```

### 3. Work in Parallel
Open separate terminal/editor sessions for each worktree.

### 4. Clean Up After Completion
```bash
# Ensure changes are committed/pushed first
git worktree remove ../myproject-bugfix
```

## When to Parallelize

| Scenario | Action |
|----------|--------|
| Tests running | Create worktree for next task |
| Long build | Start debugging in parallel |
| Comparing approaches | Create 2-3 worktrees |
| Review + development | Reviewer in one, coding in another |
| Waiting for CI | Continue feature work |

## Best Practices

1. **Naming Convention**: Use descriptive suffixes (`-feat`, `-fix`, `-explore`)
2. **Clean Commits**: Commit before creating worktrees
3. **Isolation**: Each worktree is fully independent
4. **Cleanup**: Remove worktrees when done to avoid clutter

## Guardrails

- Each worktree is isolated - changes don't affect others
- Verify changes are committed before removing worktrees
- Don't edit the same files across worktrees simultaneously
- Worktrees share the same `.git` directory (efficient)

## Example Session

```text
User: Tests are taking forever, let's work on something else

Agent: Creating parallel worktree for the next feature...

git worktree add ../myapp-auth feature/authentication

Worktree created at ../myapp-auth on branch feature/authentication.

You can:
1. Continue here while tests run
2. Open ../myapp-auth in a new terminal
3. Switch back when tests complete

Current worktrees:
- /path/myapp (main) *
- /path/myapp-auth (feature/authentication)
```

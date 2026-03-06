---
name: wrap-up
description: End-of-session ritual with change audit, quality verification, learning capture, and next-session context. Use when ending a coding session or saying goodbye.
version: 1.0.0
user-invocable: true
metadata:
  openclaw:
    requires:
      bins:
        - git
    emoji: "🎬"
---

# Wrap-Up Ritual

Structured end-of-session protocol for auditing, documenting, and preparing for the next session.

## Trigger

Use when ending a session. Invoke with `/wrap-up` or when you say "done for now", "wrapping up", "ending session", or "goodbye".

## Workflow

Execute these steps in order:

### 1. Changes Audit

```bash
git status
git diff --stat
git log --oneline -5
```

List:
- Modified files (committed and uncommitted)
- Untracked files
- Stashed changes

### 2. Quality Check

```bash
npm run lint 2>&1 | tail -10
npm run typecheck 2>&1 | tail -10
npm test -- --changed --passWithNoTests 2>&1 | tail -10
```

Report:
- ✓ or ✗ for each gate
- Any failures that need attention

### 3. Learning Capture

Review the session for:
- Mistakes made and corrections applied
- Patterns that worked well
- Insights about the codebase

Format learnings as:
```
[LEARN] Category: Specific, actionable rule

Mistake: What went wrong
Correction: How to prevent it
```

### 4. Next Session Context

Document:
- What was completed
- What's in progress
- Known blockers
- Recommended next steps

### 5. Summary

Write a one-paragraph summary of accomplishments.

## Learning Categories

| Category | Examples |
|----------|----------|
| Navigation | File paths, project structure |
| Editing | Code patterns, syntax |
| Testing | Test strategies, coverage |
| Git | Branching, commits |
| Quality | Linting, formatting |
| Context | Requirements, scope |
| Architecture | Design decisions |
| Performance | Optimization |

## Rules

- All checklist steps are mandatory
- Flag test failures before session end
- User decides: commit or stash uncommitted changes
- Require final confirmation before closing

## Output

```text
## Session Wrap-Up

### Changes
- 5 files modified
- 2 files added
- All changes committed

### Quality
✓ Lint passed
✓ Typecheck passed
✓ Tests passed (12 specs)

### Learnings Captured
[LEARN] Testing: Always mock external APIs in unit tests
[LEARN] Git: Use feature branches for multi-file changes

### Summary
Implemented user authentication with JWT tokens. Added login/logout
endpoints, middleware for protected routes, and comprehensive test
coverage. Ready for code review.

### Next Session
- Add password reset functionality
- Integrate with email service
- Update API documentation
```

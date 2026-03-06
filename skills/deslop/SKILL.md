---
name: deslop
description: Remove AI-generated code slop, unnecessary comments, and over-engineering from the current branch diff. Cleans up boilerplate before committing.
version: 1.0.0
user-invocable: true
metadata:
  openclaw:
    requires:
      bins:
        - git
    emoji: "🧹"
---

# Deslop

Remove AI-generated code artifacts and over-engineering from your changes.

## Trigger

Use when:
- After completing changes, before committing
- Code feels over-engineered
- Cleaning up before PR
- User says "clean up", "simplify", "remove boilerplate"

## Workflow

### 1. View Branch Diff

```bash
git fetch origin main
git diff origin/main...HEAD --stat
git diff origin/main...HEAD
```

### 2. Identify Slop Patterns

Scan the diff for:
- Extra comments stating the obvious
- Defensive try/catch blocks for trusted internal code
- Casts to `any` to bypass type issues
- Over-engineered abstractions for one-time operations
- Deeply nested code that could use early returns
- Backwards-compatibility hacks (`_vars`, re-exports, `// removed` comments)
- Features beyond what was requested
- Added docstrings/comments on unchanged code
- Error handling for impossible scenarios

### 3. Apply Minimal Edits

Remove identified slop with focused changes.

### 4. Verify Behavior Unchanged

```bash
npm test -- --changed --passWithNoTests 2>&1 | tail -10
npm run typecheck 2>&1 | tail -10
```

### 5. Summarize

Report what was cleaned in 1-3 sentences.

## Focus Areas

| Pattern | Example | Action |
|---------|---------|--------|
| Obvious comments | `// increment counter` above `counter++` | Remove |
| Defensive catches | try/catch around simple sync operations | Remove |
| Type bypasses | `as any` or `@ts-ignore` | Fix properly |
| Premature abstractions | Helper function used once | Inline |
| Deep nesting | 4+ levels of if/else | Use early returns |
| Compat hacks | `const _oldName = newName` | Remove unused |
| Scope creep | Features not requested | Remove |
| Redundant docs | JSDoc on obvious getter | Remove |

## Guardrails

- **Behavior unchanged** - Don't fix bugs unless clearly needed
- **Minimal edits** - Prefer small changes over broad rewrites
- **Verify unused** - Before removing, confirm it's truly unused
- **Three-line rule** - Three similar lines is better than a premature abstraction
- **Concise summary** - Keep final report to 1-3 sentences

## Output Format

```text
## Deslop Report

### Patterns Found
- 3 obvious comments in src/utils.ts
- 1 unused try/catch in src/api.ts:45
- 2 `as any` casts in src/types.ts

### Edits Applied
- Removed 3 comments (src/utils.ts)
- Removed unnecessary try/catch (src/api.ts:45)
- Fixed type annotations to remove `as any` (src/types.ts)

### Verification
✓ Tests passing
✓ Typecheck passing

### Summary
Cleaned 6 instances of AI slop: removed obvious comments,
unnecessary error handling, and type bypasses.
```

## Example

```text
User: Clean up my changes before I commit

Agent: Analyzing branch diff against main...

Found 4 patterns:

1. **Obvious comment** (src/auth.ts:12)
   ```ts
   // Check if user exists
   if (user) {
   ```

2. **Premature abstraction** (src/utils.ts:30)
   ```ts
   // Helper used only once
   function formatDate(d) { return d.toISOString(); }
   ```

3. **Scope creep** (src/api.ts:55-70)
   Added caching feature not in original request

4. **Type bypass** (src/types.ts:8)
   ```ts
   const data = response as any;
   ```

Remove these patterns? [y/n]
```

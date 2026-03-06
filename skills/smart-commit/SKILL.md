---
name: smart-commit
description: Quality-gated git commits with conventional format, staged review, and automatic issue detection. Scans for console.log, TODOs, and secrets before committing.
version: 1.0.0
user-invocable: true
metadata:
  openclaw:
    requires:
      bins:
        - git
    emoji: "📝"
---

# Smart Commit

Quality-assured git commits with conventional format and automatic scanning.

## Trigger

Use when ready to commit changes. Invoke with `/smart-commit` or when you say "commit", "save changes", or "push this".

## Workflow

1. **Check Repository Status**
   ```bash
   git status
   git diff --cached --stat
   ```

2. **Run Quality Gates**
   ```bash
   npm run lint -- --fix 2>&1 | tail -20
   npm run typecheck 2>&1 | tail -20
   npm test -- --changed --passWithNoTests 2>&1 | tail -20
   ```

3. **Scan Staged Changes**
   Look for problematic patterns:
   - `console.log` statements (except intentional logging)
   - TODO comments without ticket references
   - Hardcoded credentials or API keys
   - `.only` or `.skip` in test files
   - Debug code artifacts

4. **Draft Commit Message**
   Use conventional commit format:
   ```
   <type>(<scope>): <description>

   [optional body]

   [optional footer]
   ```

5. **Request Approval**
   Present the commit message and wait for user confirmation.

6. **Commit and Capture Learning**
   After successful commit, ask: "Any learnings from this change?"

## Commit Types

| Type | Purpose |
|------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `refactor` | Code restructuring |
| `test` | Test additions/changes |
| `docs` | Documentation |
| `chore` | Maintenance tasks |
| `perf` | Performance improvement |
| `ci` | CI/CD changes |
| `style` | Formatting only |

## Rules

- **Summary**: Max 72 characters
- **Body**: Explain *why*, not *what*
- **Staging**: Add specific files, not `git add -A`
- **Gates**: Cannot skip quality checks without explicit override
- **Secrets**: Never commit credentials

## Output

After completion, report:
- Quality gate results (pass/fail)
- Issues found and resolved
- Final commit message
- Commit hash

## Example

```text
User: commit these changes

Agent: Running quality gates...
✓ Lint passed
✓ Typecheck passed
✓ Tests passed

Scanning staged files...
⚠ Found console.log in src/api.ts:42

Suggested commit message:
feat(api): add user authentication endpoint

Adds POST /auth/login with JWT token response.
Includes rate limiting and input validation.

Remove the console.log and proceed? [y/n]
```

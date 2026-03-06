# Pro Workflow - Agent Memory

Persistent learnings captured from corrections and sessions.

## Navigation

<!-- Learnings about file paths, finding code, project structure -->

## Editing

<!-- Learnings about code changes, syntax patterns, refactoring -->

## Testing

<!-- Learnings about test patterns, mocking, coverage -->

## Git

<!-- Learnings about version control, branching, commits -->

## Quality

<!-- Learnings about linting, formatting, code review -->

## Context

<!-- Learnings about requirements, scope, user preferences -->

## Architecture

<!-- Learnings about design patterns, system structure -->

## Performance

<!-- Learnings about optimization, efficiency -->

---

## How to Add Learnings

When a correction is made or a pattern emerges:

1. Format the learning:
   ```
   [LEARN] Category: Specific, actionable statement

   Mistake: What went wrong
   Correction: How to prevent it
   ```

2. Get user approval

3. Add under the appropriate category section above

## Example Entries

### Navigation
```
[LEARN] Navigation: The database models are in src/models/, not src/db/
Mistake: Looked for User model in wrong directory
Correction: Check project structure first, models are centralized in src/models/
```

### Testing
```
[LEARN] Testing: This project uses vitest, not jest - use vi.mock() for mocking
Mistake: Used jest.mock() syntax
Correction: Check package.json for test framework before writing tests
```

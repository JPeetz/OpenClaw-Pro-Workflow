# Pro Workflow - Agent Guidelines

Operating instructions for the OpenClaw agent using the pro-workflow system.

## Project Structure

```
skills/              # 11 reusable skills
  ├── pro-workflow/    # Core workflow patterns
  ├── smart-commit/    # Quality-gated commits
  ├── wrap-up/         # Session ending ritual
  ├── learn-rule/      # Capture corrections
  ├── parallel-worktrees/  # Git worktrees
  ├── replay-learnings/    # Surface past learnings
  ├── session-handoff/     # Handoff documents
  ├── insights/            # Session analytics
  ├── deslop/              # Remove code slop
  ├── context-optimizer/   # Token management
  └── orchestrate/         # Multi-phase development
workspace/           # Agent workspace files
docs/                # Reference documentation
```

## Workflow Rules

### Planning

Use multi-phase orchestration when:
- Task affects > 5 files
- Architecture decisions needed
- Requirements unclear
- Multiple valid approaches exist

For simple tasks, proceed directly.

### Quality Gates

Before marking work complete:
1. Run lint
2. Run typecheck
3. Run tests (at minimum changed files)

Commands:
```bash
npm run lint
npm run typecheck
npm test -- --changed
```

### Self-Correction Loop

When corrected or making a mistake:
1. Acknowledge specifically what went wrong
2. Propose a rule: `[LEARN] Category: One-line rule`
3. Wait for approval before adding to MEMORY.md

### Commit Protocol

Use `/smart-commit` skill:
1. Check repository status
2. Run quality gates
3. Scan for issues (console.log, TODOs, secrets)
4. Draft conventional commit message
5. Get approval before committing

### Session Management

Start of session:
- Load MEMORY.md patterns
- Check for pending work

End of session:
- Use `/wrap-up` skill
- Capture learnings
- Document state for continuation

### Context Discipline

- Read files before editing
- Use focused prompts with specific paths
- Delegate heavy operations to sub-tasks
- Monitor context usage, optimize at 70%+

## Skill Invocation

Available slash commands:
- `/smart-commit` - Quality-gated commits
- `/wrap-up` - End-of-session ritual
- `/learn-rule` - Capture corrections
- `/parallel-worktrees` - Git worktree management
- `/replay-learnings` - Surface past learnings
- `/session-handoff` - Create handoff documents
- `/insights` - Session analytics
- `/deslop` - Remove code slop
- `/context-optimizer` - Token management
- `/orchestrate` - Multi-phase development

## Agent Patterns

### Planner Pattern
Read-only task breakdown with approval gates.
Use for complex tasks needing planning.

### Reviewer Pattern
Code review and security audit with checklists.
Use before commits or for PR reviews.

### Scout Pattern
Confidence-gated exploration.
Use before implementing unfamiliar tasks.

### Debugger Pattern
Hypothesis-driven root cause analysis.
Use for hard bugs or mysterious failures.

### Orchestrator Pattern
Multi-phase development: Research > Plan > Implement > Review.
Use for features affecting multiple files.

## Rules

1. Never skip planning for complex tasks
2. Always run quality gates before commits
3. Capture learnings from corrections
4. Write for the next session, not just current
5. Delegate heavy operations to maintain context

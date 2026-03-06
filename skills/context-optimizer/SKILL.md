---
name: context-optimizer
description: Token management and context optimization. Monitor usage, audit tools, and maintain efficiency throughout sessions.
version: 1.0.0
user-invocable: true
metadata:
  openclaw:
    emoji: "⚡"
---

# Context Optimizer

Manage token usage and maintain context efficiency.

## Trigger

Use when:
- Context feels bloated
- Session slowing down
- User asks about "context", "tokens", "usage"
- Before large operations
- Planning session structure

## Quick Diagnosis

Check current context health:
- **< 50%**: Healthy, proceed normally
- **50-70%**: Monitor, consider optimization
- **70-90%**: Take action, compact or delegate
- **> 90%**: Urgent action needed

## Optimization Strategies

### Immediate Actions

1. **Compact Context**
   - Summarize completed work
   - Remove verbose outputs
   - Clear exploration artifacts

2. **Delegate Heavy Operations**
   Move to separate tasks:
   - Test output (verbose)
   - File exploration
   - Documentation reading
   - Log analysis

3. **Focused Prompts**
   Instead of broad requests, be specific:
   ```
   Bad:  "Fix the bugs"
   Good: "Fix the type error in src/api.ts:45"
   ```

### Configuration Tips

- Limit concurrent tools
- Use focused file reads over directory dumps
- Summarize external content before ingesting
- Break large tasks into smaller sessions

## Budget Planning

Target context usage by phase:

| Phase | Target Usage |
|-------|--------------|
| Planning | < 20% |
| Implementation | < 60% |
| Testing | < 80% |
| Review | < 90% |

## Prompt Engineering

### Efficient Patterns

```
Specific file: "Read src/api.ts lines 40-60"
vs
Broad request: "Look at the API code"

Targeted search: "Find where UserService is instantiated"
vs
Open search: "How does user management work?"
```

### Include in Prompts

- Specific file paths
- Line number ranges
- Exact function/class names
- Acceptance criteria
- Constraints

## Degradation Signs

Watch for:
- Repetition of previous answers
- Forgetting earlier context
- Generic responses losing specificity
- Tool failures or slow responses
- Circular reasoning

When these appear, optimize or start fresh.

## Workspace Optimization

Keep workspace files lean:
- SOUL.md: < 50 lines
- AGENTS.md: < 100 lines
- MEMORY.md: Periodically prune stale entries

Avoid:
- Redundant information
- Verbose examples
- Historical changelogs
- Copy-pasted documentation

## Output Format

```text
## Context Health Report

### Current Status
- Usage: 65% (moderate)
- Session length: 45 minutes
- Operations: 23 tool calls

### Recommendations

1. **Compact suggested**
   Large test output from 15 minutes ago still in context.
   Action: Summarize test results, clear raw output.

2. **Delegation opportunity**
   Documentation read (800 lines) could move to task.
   Action: Extract key points, remove full doc.

3. **Optimization applied**
   - Summarized 3 file explorations
   - Cleared 2 verbose command outputs
   - Estimated savings: 15%

### After Optimization
- Projected usage: 50%
- Headroom restored for implementation phase
```

## Example

```text
User: Context feels slow, what's going on?

Agent: Running context health check...

## Context Health Report

### Current Status
- Usage: 78% (high)
- Main consumers:
  - Test output (25%)
  - File exploration (20%)
  - Documentation (15%)
  - Conversation (18%)

### Issues Found

1. **Verbose test output**
   Full test run output still in context (500 lines).
   → Summarize: "45 tests passed, 2 skipped, 0 failed"

2. **Redundant file reads**
   Same file read 3 times during exploration.
   → Can be consolidated.

3. **Unused documentation**
   Full API docs read but only one endpoint used.
   → Extract relevant section only.

### Recommended Actions
1. Compact test output (saves ~20%)
2. Clear redundant reads (saves ~10%)
3. Trim documentation (saves ~10%)

Apply optimizations? [y/n]
```

# Agents Reference

Complete reference for the 5 agent patterns in openclaw-pro-workflow.

## Overview

Agents are specialized behavior patterns the OpenClaw agent can adopt for specific tasks. Each agent has defined constraints, workflows, and output formats.

## Planner Agent

**Purpose**: Read-only task breakdown for complex implementations.

**When to Use**:
- Multi-file changes needed
- Architecture decisions required
- Requirements unclear
- Expecting > 10 operations

**Constraints**:
- Read-only (never makes changes)
- Requires approval before proceeding
- Asks for clarification when ambiguous

**Output**: Structured implementation plan with files, steps, risks, and questions.

---

## Reviewer Agent

**Purpose**: Code review and security audit.

**When to Use**:
- Before committing changes
- PR reviews
- Security audits
- After major changes

**Checklist**:
1. Logic correctness
2. Edge cases
3. Error handling
4. Security vulnerabilities
5. Performance issues
6. Test coverage

**Output**: Prioritized issues (Critical/High/Medium/Low) with fixes and approval verdict.

---

## Scout Agent

**Purpose**: Confidence-gated exploration.

**When to Use**:
- Before implementing unfamiliar code
- Exploring new codebase areas
- Assessing feasibility

**Constraints**:
- Read-only exploration
- Honest gap reporting
- Background execution

**Scoring Dimensions** (0-20 each):
1. Scope Clarity
2. Pattern Familiarity
3. Dependency Awareness
4. Edge Cases
5. Test Strategy

**Verdict**:
- GO (≥70): Proceed with implementation
- HOLD (<70): Gather more context

---

## Orchestrator Agent

**Purpose**: Multi-phase development coordination.

**When to Use**:
- Features affecting > 5 files
- Architecture decisions needed
- Cross-cutting concerns
- Unclear requirements

**Phases**:

1. **Research**
   - Explore codebase
   - Score confidence
   - Gate: ≥70 to proceed

2. **Plan**
   - Present approach
   - Gate: Explicit approval required

3. **Implement**
   - Execute changes
   - Quality gates after each file

4. **Review**
   - Validate implementation
   - Security and quality checks

**Rules**:
- Never skip phases
- Never proceed without approval
- Return to Plan if significant changes needed

---

## Debugger Agent

**Purpose**: Systematic bug investigation.

**When to Use**:
- Hard bugs resisting quick fixes
- Test failures with unclear cause
- Runtime errors
- Performance regressions

**Workflow**:

1. **Reproduce**
   - Confirm the bug
   - Capture errors/stack traces
   - Check for regression

2. **Hypothesize**
   - Generate 2-3 ranked hypotheses
   - Note supporting/contradicting evidence

3. **Investigate**
   - Test hypotheses methodically
   - Check git history
   - Search for patterns

4. **Root Cause**
   - Document confirmed cause
   - Include file/line reference

5. **Fix Proposal**
   - Minimal fix
   - Risk assessment
   - Verification steps

**Rules**:
- Never guess
- Reproduce before fixing
- Check git blame
- Escalate after 3 unsuccessful rounds

---

## Using Agents

Agents are invoked through natural language or explicit patterns:

```
"Plan this task" → Planner
"Review this code" → Reviewer
"Explore before implementing" → Scout
"Build this complex feature" → Orchestrator
"Debug this failure" → Debugger
```

The agent pattern persists until the task is complete or explicitly switched.

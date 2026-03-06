---
name: insights
description: Session analytics, learning patterns, and correction trends. Shows productivity metrics and suggests improvements.
version: 1.0.0
user-invocable: true
metadata:
  openclaw:
    emoji: "📊"
---

# Session Insights

Analytics and pattern analysis for coding sessions.

## Trigger

Use when:
- User asks for "stats", "analytics", "insights"
- User wants to see "progress", "patterns", "trends"
- Reviewing session productivity
- Understanding correction patterns

## Data Sources

Gather information from:
- Learning logs (MEMORY.md)
- Session history
- Git activity

```bash
# Recent file modifications
git log --oneline --since="1 week ago" --format="%h %s" | head -20

# User's commit frequency
git shortlog -sn --since="1 month ago" | head -10
```

## Metrics

### Session Statistics
- Session duration
- Files edited
- Corrections made
- Learnings captured
- Context usage

### Learning Analytics
Categorize captured learnings:

| Category | Count | Last Applied |
|----------|-------|--------------|
| Navigation | 12 | Today |
| Testing | 8 | 2 days ago |
| Git | 5 | 1 week ago |
| ... | ... | ... |

### Correction Heatmap
Identify areas with frequent corrections:

```
High correction rate:
- File paths (15 corrections)
- Test mocking (10 corrections)
- API endpoints (8 corrections)

Low correction rate:
- Git operations (2 corrections)
- Code style (1 correction)
```

### Productivity Trends
- Average session length
- Correction rate over time
- Learning capture rate

## Analysis Features

### Stale Learnings
Patterns learned but never applied - might be outdated or overly specific.

### Hot Learnings
Frequently corrected but not yet systematized - candidates for new rules.

### Formalization Suggestions
When informal patterns should become codified rules.

## Output Format

```text
## Session Insights

### Current Session
- Duration: 45 minutes
- Files edited: 12
- Corrections: 3
- Learnings captured: 2
- Context usage: 45%

### Category Breakdown
| Category | Learnings | Applications |
|----------|-----------|--------------|
| Navigation | 12 | 28 |
| Testing | 8 | 15 |
| Architecture | 5 | 12 |
| Git | 5 | 8 |
| Editing | 4 | 6 |

### Most Applied Learnings
1. "Use relative imports in src/" - 12 applications
2. "Mock fetch in tests" - 8 applications
3. "Feature branches from develop" - 6 applications

### Stale Learnings (not applied recently)
1. "Legacy API uses XML" - last applied 30 days ago
2. "IE11 requires polyfills" - last applied 45 days ago

### Hot Patterns (frequent corrections, no rule yet)
1. "Forgetting to update types after API changes" - 5 corrections
   → Suggest: Create learning about type sync workflow

### Correction Trends
- This week: 12 corrections (↓ from 18 last week)
- Most improved: File navigation (3 → 1)
- Needs attention: Test setup (2 → 5)

### Recommendations
1. Formalize "update types after API changes" as a learning
2. Review stale learnings - consider removing outdated ones
3. Navigation patterns well-established - low correction rate
```

## Rules

- Focus on actionable insights, not raw data
- Highlight improvements and areas needing attention
- Suggest when informal patterns should become rules
- Compare trends over time when data is available

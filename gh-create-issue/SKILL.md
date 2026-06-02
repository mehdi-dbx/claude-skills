# Create GitHub Issue (with full context)

Create a GitHub issue with maximum technical context so the fixing agent can work autonomously without re-analyzing the codebase.

Triggered when user says /gh-create-issue, "create issue", "file issue", "open issue", or similar.

## Instructions

Every issue MUST include:

### 1. Title
Short, specific, actionable. Not vague.

### 2. Body structure

```markdown
## Problem
What's wrong or missing. User-facing description.

## Expected behavior
What should happen instead.

## Technical context
- **Affected files**: exact paths to files that need changing
- **Existing pattern**: if a similar feature exists elsewhere, reference the exact file:line where it's implemented
- **Key functions/components**: name them, with file paths
- **Data flow**: how the data moves (API endpoint -> component -> render)

## Fixing instructions
Step-by-step what the fixing agent should do:
1. Read file X, find function Y
2. Follow the pattern at file:line Z (existing similar implementation)
3. Make change A
4. Rebuild frontend if UI change: `cd visual/frontend && npx vite build && cp -r dist/* ../../brickforge/static/`
5. Verify with: curl/browser check

## References
- Related PRs, issues, or code patterns
- docs/context-for-claude-code.md for project overview
```

### 3. Before creating
- Read the affected files to get accurate line numbers
- Find the existing pattern being referenced
- Verify file paths are correct
- Use `gh issue create --repo <owner/repo>` to create

### 4. Labels
Add labels if relevant: `bug`, `enhancement`, `ui`, `backend`, `setup-panel`

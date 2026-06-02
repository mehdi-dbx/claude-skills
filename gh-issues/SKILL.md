# GitHub Issues

List, view, and manage GitHub issues for the current repo.

Triggered when user says /gh-issues, "list issues", "show issues", "open issues", "what issues", or similar.

## Instructions

1. Detect the current repo from git remote:
```bash
gh repo view --json nameWithOwner -q .nameWithOwner
```

2. Based on user intent:

### List open issues (default)
```bash
gh issue list --repo <owner/repo>
```

### List all issues (including closed)
```bash
gh issue list --repo <owner/repo> --state all
```

### View a specific issue
```bash
gh issue view <number> --repo <owner/repo>
```

### Filter by label
```bash
gh issue list --repo <owner/repo> --label <label>
```

3. Present results in a clean table format.
4. If the user wants to fix an issue, read the issue details and proceed with implementation.

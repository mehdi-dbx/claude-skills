# GitHub Pull Requests

List, view, and manage pull requests for the current repo.

Triggered when user says /gh-pr, "list PRs", "show PRs", "open PRs", "what PRs", or similar.

## Instructions

1. Detect the current repo from git remote:
```bash
gh repo view --json nameWithOwner -q .nameWithOwner
```

2. Based on user intent:

### List open PRs (default)
```bash
gh pr list --repo <owner/repo>
```

### List all PRs (including closed/merged)
```bash
gh pr list --repo <owner/repo> --state all
```

### View a specific PR
```bash
gh pr view <number> --repo <owner/repo>
```

### View PR diff
```bash
gh pr diff <number> --repo <owner/repo>
```

### Check PR status (CI, reviews)
```bash
gh pr checks <number> --repo <owner/repo>
```

3. Present results in a clean table format.
4. If the user wants to review a PR, invoke `/gh-review-pr` for a full parallel review.

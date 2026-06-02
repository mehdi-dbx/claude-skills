# Claude Code Skills

Global skills for Claude Code. Drop into `~/.claude/skills/` for cross-project availability.

## Skills

| Skill | Description |
|-------|-------------|
| `/fix` | Verified implementation -- mandatory build/server/API verification before reporting done |
| `/gh-fix-issue` | Fix GitHub issues with verified implementation + PR workflow |
| `/gh-create-issue` | Create issues with full technical context for autonomous fixing |
| `/gh-issues` | List and view GitHub issues |
| `/gh-pr` | List and view GitHub PRs |
| `/gh-review-pr` | Fresh-context parallel PR review with subagents |
| `/deep-think` | Inch-by-inch engineering -- step through problems one wall at a time |
| `/q` | Read-only Q&A mode |
| `/recap` | One-line session summary |

## Install

```bash
cp -r */ ~/.claude/skills/
```

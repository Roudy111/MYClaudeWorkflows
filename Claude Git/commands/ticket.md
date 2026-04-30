# /ticket

<!-- Global command. Works in any git repo. No external dependencies. -->

Summarize the last N git commits grouped by Jira ticket ID.

## Setup

1. Read N from `$ARGUMENTS` — if empty or not a number, default to **10**
2. Run `git status` to confirm this is a valid git repo
3. Run `git branch --show-current` to get the current branch name
4. Run `git log --oneline -$ARGUMENTS` to get the commits

## Parsing

- Extract Jira ticket IDs from commit messages — match patterns like `ABC-123`, `FE-42`, `PROJ-7` (uppercase letters, dash, numbers)
- A commit can only belong to one ticket — use the first match found in the message
- Commits with no ticket ID go under **Other**

## Output Format

Print a plain text summary exactly like this — no extra commentary before or after:

```
Branch: <current-branch>
Commits: <N>

PROJ-123
- fix: remove duplicate submit handler
- feat: add address validation

FE-456
- chore: update avatar upload endpoint

Other
- bumped node version
```

Keep it short and scannable. No markdown headers, no bold, no extra whitespace between items within a group.

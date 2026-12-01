# git-and-github

How agents use Git and GitHub: no writes without explicit user consent, no creating or switching worktrees without permission, and reading comments and pull request descriptions back after sending them. Read-only operations are unaffected.

## Included

- `git-and-github` instruction (`.apm/instructions/git-and-github.instructions.md`): the short, always-applied rule. For Cursor, APM deploys it to `~/.cursor/rules/git-and-github.mdc` (needs APM 0.39 or later). Cursor does not load that folder globally yet, so also paste the instruction body into Cursor Settings, User Rules.
- `git-and-github` skill (`.apm/skills/git-and-github/SKILL.md`): the full rule, with the list of write operations and examples. It also covers OpenCode, where APM doesn't deploy instructions at user scope.

Keep both in sync when the rule changes.

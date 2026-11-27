# git-usage

How agents use Git and GitHub: no writes without explicit user consent, and no creating or switching worktrees without permission. Read-only operations are unaffected.

## Included

- `git-usage` instruction (`.apm/instructions/git-usage.instructions.md`): the short, always-applied rule. For Cursor, APM deploys it to `~/.cursor/rules/git-usage.mdc` (needs APM 0.39 or later).
- `git-usage` skill (`.apm/skills/git-usage/SKILL.md`): the full rule, with the list of write operations and examples. It also covers OpenCode, where APM doesn't deploy instructions at user scope.

Keep both in sync when the rule changes.

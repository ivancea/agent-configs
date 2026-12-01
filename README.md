# agent-configs

APM package collection for reusable agent rules and skills.

## Modules

- [`agent-tts`](./agent-tts): optional text-to-speech feedback for agent progress updates.
- [`agent-review-team`](./agent-review-team): explicit-only multi-agent review workflow with a `/review-team` skill and private specialized reviewer agents.
- [`code-comments`](./code-comments): code comments describe the current code on its own.
- [`git-and-github`](./git-and-github): requires explicit, unambiguous user consent before Git or GitHub write operations, permission before creating or switching worktrees, and reading comments and pull request descriptions back after sending them. A skill plus an always-applied rule.

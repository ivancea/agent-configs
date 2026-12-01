---
description: "Git and GitHub: no version-control writes without explicit consent, no worktree changes without permission, and read comments back after sending them."
applyTo: "**"
---
# Git and GitHub

## Writes

Never perform a Git, `gh`, GitHub, or other version-control write operation (staging, commits, history changes, branches, pushes, fetches into local refs, pull request or issue edits, labels, comments, and similar) unless the user explicitly and unambiguously requested that operation.

- Requests to inspect, check, review, compare, or explain authorize read-only operations only.
- Consent for one write doesn't authorize others.
- If a request is ambiguous and can't be completed read-only, ask the user to confirm the specific write.

The `git-and-github` skill has the full list and examples.

## Worktrees

Never create a git worktree, or change to a different worktree, without the user's explicit permission. If you want to, ask first and state why.

Elasticsearch worktrees are in `C:/elasticsearch-N`, where N is an incrementing number.

## GitHub

When sending or updating comments, or pull request descriptions, always read them afterwards to check for issues such as wrong formatting.

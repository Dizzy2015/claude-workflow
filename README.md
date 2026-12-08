# claude-workflow

Shared Claude Code setup: hooks, slash commands, and project conventions.

## What's included

- `.claude/settings.json`: auto-formats edited files and blocks edits to secret or env files
- `.claude/commands/ship.md`: `/ship` runs checks, drafts a commit message, and opens a PR after approval
- `.claude/commands/review.md`: `/review` checks the current diff for correctness, security, and tests
- `CLAUDE.md`: project conventions Claude reads at the start of each session

## Setup

1. Install `jq` and `prettier` (or swap the formatter in `settings.json`).
2. Fill in the commands in `CLAUDE.md`.
3. Open the project in Claude Code and run `/review` to test the setup.

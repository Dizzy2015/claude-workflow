---
description: Run checks, write a commit message, and prepare a pull request
---

Prepare the current changes for a pull request.

1. Run `git status` and `git diff` to see what changed. Stop and report if nothing has changed.
2. Run the project's test and lint commands. Use the commands listed in CLAUDE.md. If any fail, stop and report the failures without committing.
3. Draft a commit message in the imperative mood. Keep the subject under 72 characters, and add a short body explaining why the change was made.
4. Show me the proposed commit message and the list of files to be staged. Wait for my approval before running `git commit`.
5. After I approve, commit, push the branch, and open a pull request with `gh pr create`. Put a summary and a test plan in the PR description.

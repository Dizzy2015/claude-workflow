---
description: Review the current diff for correctness, security, and missing tests
---

Review the current changes without editing any files.

1. Run `git diff` (or `git diff main...HEAD` if there are committed changes on this branch).
2. Check for:
   - Logic errors and unhandled edge cases
   - Security issues: injection, leaked secrets, unsafe file or network access
   - Missing or outdated tests for changed behavior
   - Unclear names or dead code
3. Report findings grouped as **Must fix**, **Should fix**, and **Nice to have**. For each one, give the file, the line, and a short reason.
4. If there are no problems, say so in one sentence. Don't invent issues.

---
name: pr
description: Commit all diffs on the current branch and open a PR with a short, human-sounding description.
allowed-tools: Bash(git *), Bash(gh pr *), Bash(ls *), Bash(cat *), Write
---

Write the description from conversation memory. Do not read the diff.

1. Stage everything except `HANDOFF.md` and `HANDOVER.md`. Commit and push. Branch out if on main.
2. Write the description.
   - Title: one line, what changed.
   - Body: two or three sentences, like a teammate wrote it. What changed in behavior terms, and why.
   - Name any breaking change, migration, or unfinished part.
   - No file lists, code details, bullets, "this PR", or testing boilerplate.
3. If `.github/pull_request_template.md` exists (any case), fill it in. Keep its sections and HTML comments as-is.
4. Write the body to `.git/PR_BODY.md` and run `gh pr create --title "<title>" --body-file .git/PR_BODY.md`. If a PR exists, use `gh pr edit` instead.

Return the PR URL.

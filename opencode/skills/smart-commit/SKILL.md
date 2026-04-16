---
name: smart-commit
description: >
  Commits all pending git changes by grouping them into logical,
  feature-based commits. Use this when the user asks to commit pending
  changes, stage and commit, or organize commits. Do NOT use for
  single-file commits or when the user specifies a custom message.
---

## Goal

Stage and commit all pending changes, grouping them by feature or fix.
Each commit must be a single English line, conventional-commit style,
with no scope labels (no `feat(web):`, no `fix(api):`).

## Rules

- Inspect all unstaged and staged changes with `git status` and `git diff`
- Group related changes into logical units (one commit per feature/fix/chore)
- Commit message format: `<type>: <short imperative description>`
  - Allowed types: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `style`, `perf`
  - NO scope in parentheses â€” write `feat: add user auth` not `feat(api): add user auth`
  - Message must be a single line (no body, no footer)
  - Written in English
  - Imperative mood: "add", "fix", "update", not "added", "fixed"
  - Max 72 characters
- Stage only the files belonging to each group before committing
- After all commits, run `git log --oneline -10` to show a summary

## Steps

1. Run `git status` to list all modified, added, and deleted files
2. Run `git diff` (and `git diff --cached`) to understand what changed
3. Mentally group files by the feature or fix they belong to
4. For each group:
   a. `git add <files in group>`
   b. `git commit -m "<type>: <message>"`
5. Repeat until all changes are committed
6. Show the final `git log --oneline -10`

## Examples of valid commit messages

- `feat: add JWT authentication middleware`
- `fix: resolve null pointer on user fetch`
- `refactor: extract payment service into separate module`
- `chore: update dependencies`
- `docs: add API usage examples to README`

## Examples of invalid commit messages

- `feat(api): add endpoint` â†’ scope not allowed
- `Added new feature` â†’ not imperative, no type prefix
- `fix: corrigir bug no login` â†’ must be English
- Multi-line commit messages â†’ only one line allowed

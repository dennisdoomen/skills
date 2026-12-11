---
name: fixup-commits
description: >
  Incorporates working-directory changes into a specific existing commit that is NOT the tip
  (HEAD) of the branch, using a fixup commit and an autosquashing rebase. Use this skill whenever
  the user asks to fold, merge, or incorporate changes into an earlier or specific commit, or
  mentions fixup commits or autosquash. `git commit --amend` only works when the target commit
  is HEAD; for any other commit in history, use this workflow instead.
---

# Fixup Commits

Use this when the user wants the current working-directory (or staged) changes absorbed into a
commit that already has other commits on top of it. Amending only rewrites HEAD, so an older
commit needs a fixup commit plus a rebase that squashes it into place.

## Steps

1. Identify the target commit's SHA (e.g. via `git log --oneline`).
2. Stage and create the fixup commit:
   ```
   git add <files>
   git commit --fixup=<target-sha>
   ```
3. Run an autosquashing rebase so the fixup commit is folded into the target without opening an
   editor. `GIT_SEQUENCE_EDITOR=true` makes git accept the todo list `--autosquash` already
   generated (fixup commits reordered directly under their targets) instead of pausing to let you
   edit it:
   ```
   GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash <target-sha>~1
   ```
   In PowerShell, set the variable first: `$env:GIT_SEQUENCE_EDITOR = "true"; git rebase -i --autosquash <target-sha>~1`, then remove it again with `Remove-Item Env:GIT_SEQUENCE_EDITOR`.
   If `<target-sha>` is the very first commit on the branch (no parent to rebase onto), use
   `--root` instead of `<target-sha>~1`.

## After rewriting history

The target commit gets a new SHA, and so does everything after it. If that branch was already
pushed, a plain `git push` will be rejected. Push to `origin` (the fork) only:
```
git push origin <branch> --force-with-lease=<branch>:<old-sha>
```
`<old-sha>` is the commit the branch on `origin` pointed to before the rebase. A bare `--force-with-lease`
gives no protection after a background fetch.
Rewriting shared history affects anyone else who has the old commits checked out, so confirm with
the user before force-pushing a branch others might be working from.

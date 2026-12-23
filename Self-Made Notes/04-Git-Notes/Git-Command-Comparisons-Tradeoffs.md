# Git Command Comparisons & Tradeoffs

## merge vs rebase

| Criteria | `git merge` | `git rebase` |
|---|---|---|
| History shape | Preserves exact history, adds a merge commit | Rewrites commits on top of target, linear history |
| Safety on shared branches | Safe - doesn't rewrite existing commits | Unsafe on already-pushed/shared commits (rewrites hashes) |
| Commit hashes | Unchanged | Changed (new commits created) |
| Best for | Integrating into a shared/public branch (e.g. `main`) | Cleaning up your own local branch before sharing/PR |
| Conflict resolution | Resolve once, in a single merge commit | May need to resolve the same conflict repeatedly, once per replayed commit |

## git fetch vs git pull

| Criteria | `git fetch` | `git pull` |
|---|---|---|
| What it does | Downloads remote changes only | Downloads and merges (fetch + merge) in one step |
| Changes your branch? | No - only updates `origin/<branch>` refs | Yes - merges into your current branch immediately |
| Safety | Safer - review before integrating | Faster but can surprise you with an immediate merge/conflict |
| When to use | You want to inspect remote changes first | You're confident and just want to sync quickly |

## git reset vs git revert vs git checkout --

| Criteria | `git reset` | `git revert` | `git checkout -- <file>` / `git restore` |
|---|---|---|---|
| Scope | Moves branch pointer (and optionally index/working dir) | Creates a new commit that undoes a previous commit | Discards uncommitted changes to a specific file |
| Rewrites history? | Yes (if used on pushed commits - risky) | No - adds history, never deletes it | N/A (no commit involved) |
| Safe on shared branches? | No | Yes - safe to use on `main`/shared branches | N/A |
| Typical use | Undo local, unpushed commits | Undo a commit that's already been pushed/shared | Discard a local edit you don't want |

## git stash vs a WIP commit

| Criteria | `git stash` | WIP commit |
|---|---|---|
| Visibility in history | Invisible - not part of commit log | Shows up in `git log` (until squashed) |
| Convenience | Quick, no commit message needed | Requires a commit message |
| Best for | Short context-switch (e.g. urgent bug) | Longer-lived incomplete work you want trackable/pushable |

## git rebase vs git cherry-pick

| Criteria | `git rebase` | `git cherry-pick` |
|---|---|---|
| Scope | Replays an entire branch's commits onto a new base | Applies one specific commit onto the current branch |
| Use case | Keep a whole feature branch's history linear/current | Grab a single fix/commit without the rest of its branch |

## Exam/Interview Tips

- "Undo a commit that's already on a shared branch others pulled" -> **`git revert`**, never `reset` (don't rewrite shared history).
- "I need just one bug-fix commit from a branch that isn't ready to merge" -> **`git cherry-pick`**.
- "I accidentally deleted commits with a hard reset" -> **`git reflog`** to find them, then reset/cherry-pick back.

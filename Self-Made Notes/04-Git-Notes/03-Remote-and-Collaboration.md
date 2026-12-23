# Remote and Collaboration

## Remotes

A "remote" is a named reference to another copy of the repository (usually on GitHub/GitLab/CodeCommit).

```bash
git remote -v                        # list remotes
git remote add origin <url>          # add a remote named "origin"
```

## Pushing and Pulling

```bash
git push origin main                 # send local commits to the remote
git pull origin main                 # fetch + merge remote changes into current branch
git fetch origin                     # download remote changes WITHOUT merging them
```

**`git fetch`:**

- Fetches changes from a remote repository without merging them.
- Updates your local view of the remote's branches (`origin/main`).
- Leaves your own branches untouched, so you can inspect what changed before deciding to merge.

> **Use case scenario:** before starting your day, run `git fetch origin` to see what teammates pushed overnight (`git log origin/main`), review it, and only then `git merge origin/main` when ready - safer than `git pull`, which merges immediately.

## Inspecting Changes and History

**`git diff`** - show changes between commits, between a commit and the working tree, between branches, etc.

```bash
git diff                       # unstaged changes vs last commit
git diff --staged              # staged changes vs last commit
git diff main..feature/x       # changes between two branches
```

> **Use case:** before committing, run `git diff` to review exactly what you're about to save - catches accidental debug code (e.g. a stray `print()`) before it ships.

**`git blame`** - show who made changes to a file and when, line by line.

```bash
git blame app.py
git blame -L 40,60 app.py      # only lines 40-60
```

> **Use case scenario:** a bug was introduced in `app.py` around line 52. `git blame -L 45,55 app.py` shows which commit (and author) last touched each of those lines, so you know who to ask or which commit/PR explains the change.

## Pull Requests (Concept)

Not a raw Git command - a GitHub/GitLab/CodeCommit workflow feature:

1. Push a branch.
2. Open a PR/MR against `main`.
3. Teammates review and comment.
4. Merge through the platform (which runs a merge/rebase under the hood).

Enables code review before integration.

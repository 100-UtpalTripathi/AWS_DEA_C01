# Branching and Merging

## Why Branch?

A branch is just a movable pointer to a commit. Branching lets you develop a feature or fix in isolation without touching the stable `main` line, then integrate it back when ready.

## Basic Branch Commands

```bash
git branch                     # list local branches
git branch <name>              # create a new branch (doesn't switch to it)
git switch <name>              # switch to an existing branch
git switch -c <name>           # create AND switch in one step
git branch -d <name>            # delete a merged branch
```

> **Example:** `git switch -c feature/login-page` creates and moves you onto a new branch to build a login page without affecting `main`.

## Merging

```bash
git switch main
git merge feature/login-page
```

- If `main` hasn't changed since the branch was created, this is a **fast-forward** merge (just moves the pointer).
- If both branches changed, Git creates a **merge commit** with two parents.

## Merge Conflicts

A conflict happens when the same lines were changed differently on both branches. Git marks the conflicting section in the file:

```
<<<<<<< HEAD
current branch's version
=======
incoming branch's version
>>>>>>> feature/login-page
```

**Resolution steps:**

1. Manually edit the file to the correct final version.
2. Remove the conflict markers.
3. `git add <file>`
4. `git commit`

> **Use case scenario:** two teammates both edited the same function in `utils.py` on different branches. Merging surfaces the conflict; whoever merges resolves it by deciding which version (or a combination) is correct.

## Merge vs Rebase (Preview)

- `merge` preserves exact history with a merge commit.
- `rebase` rewrites your branch's commits on top of the target branch for a linear history.
- Use merge for shared/public branches, rebase for cleaning up your own local branch before sharing it.

See the full comparison: [Git-Command-Comparisons-Tradeoffs.md](Git-Command-Comparisons-Tradeoffs.md).

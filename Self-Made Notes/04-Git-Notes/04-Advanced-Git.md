# Advanced Git

## git stash

**Definition:** temporarily save changes that are not yet ready for a commit, without committing them, so you can switch context cleanly.

```bash
git stash                      # save working directory changes, revert to clean state
git stash list                 # see all stashed entries
git stash pop                  # restore the most recently stashed changes (and remove it from the list)
git stash apply                # restore without removing from the stash list
git stash push -m "wip: login" # stash with a descriptive message
```

> **Use case scenario:** you're mid-way through a feature when an urgent production bug comes in. `git stash` saves your half-finished work and gives you a clean working directory; you switch branches, fix the bug, switch back, then `git stash pop` to resume exactly where you left off.

## git rebase

**Definition:** reapply changes from one branch onto another, often used to integrate changes from one branch into another while keeping history linear (no merge commit).

```bash
git switch feature/login
git rebase main                 # replay feature/login's commits on top of latest main
```

> **Use case scenario:** `main` has moved forward while you worked on `feature/login`. Instead of merging (which adds a merge commit), `git rebase main` replays your commits as if you'd started from the latest `main`, producing a clean, linear history - preferred before opening a PR so the reviewer sees a tidy commit sequence.

**Interactive rebase** - squash/edit commit history before sharing:

```bash
git rebase -i HEAD~3            # interactively edit the last 3 commits
```

Lets you squash messy "wip" commits into one clean commit, reorder commits, or edit commit messages.

> **Golden rule:** never rebase commits that have already been pushed and that others may have based work on - it rewrites commit hashes and breaks their history. Safe to rebase only local/unshared branches.

## git cherry-pick

**Definition:** apply changes from a specific commit onto the current branch, without merging the whole branch it came from.

```bash
git cherry-pick <commit-hash>
```

> **Use case scenario:** a critical bug fix was committed on `feature/new-ui` (not yet ready to merge in full), but production (`main`) needs just that one fix right now. `git cherry-pick <hash-of-the-fix-commit>` applies only that single commit onto `main`, without pulling in the rest of the unfinished feature work.

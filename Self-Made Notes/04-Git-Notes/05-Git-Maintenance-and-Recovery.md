# Git Maintenance and Data Recovery

## git fsck

**Definition:** check the database (the `.git` object store) for errors - verifies the integrity of objects and connectivity of the commit graph.

```bash
git fsck
git fsck --full --unreachable    # also report unreachable (dangling) objects
```

> **Use case scenario:** suspected repository corruption (e.g. after a disk issue or an interrupted operation). `git fsck` scans for broken links or corrupted objects and reports dangling commits - often the first step before attempting recovery.

## git gc

**Definition:** clean up and optimize the local repository - compresses loose objects into packfiles and removes genuinely unreachable, unreferenced data.

```bash
git gc                            # standard cleanup
git gc --aggressive                # more thorough (slower) optimization
```

> **Use case scenario:** a long-lived repo accumulates thousands of loose objects over years of history, making it slow and bloated on disk. `git gc` repacks everything efficiently - Git also runs a lightweight version of this automatically in the background periodically.

## git reflog

**Definition:** records when the tips of branches and other refs were updated in the local repository - a safety net log of everything `HEAD` has pointed to, even commits no longer reachable from any branch.

```bash
git reflog
git reset --hard HEAD@{2}         # jump back to where HEAD was 2 moves ago
```

> **Use case scenario - the classic "I lost my commits" recovery:** you ran `git reset --hard` and deleted what looked like 3 commits of work. Because `reflog` tracks every `HEAD` movement (not just the current branch state), `git reflog` shows the commit hash from right before the reset; `git reset --hard <that-hash>` or `git cherry-pick <that-hash>` brings the "lost" work back. This works because Git doesn't actually delete commit objects immediately - they become unreachable but stay in the object database until `git gc` eventually prunes them.

> **Tip:** `reflog` is local only - it is not pushed to remotes and is not shared between clones. It's your personal undo history for this one local repo.

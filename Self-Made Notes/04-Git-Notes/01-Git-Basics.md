# Git Basics

## What Is Git?

Git is a distributed version control system (DVCS) - every clone of a repository is a full copy of the history, not just a pointer to a central server. This is the key difference from older centralized systems (e.g. SVN).

## Setting Up

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

> **Use case:** run once per machine so every commit is correctly attributed to you.

## Creating / Cloning a Repository

```bash
git init                      # start a new repo in the current folder
git clone <url>                # copy an existing remote repo locally
```

> **Example:** `git clone https://github.com/org/repo.git` downloads the full history of `repo` into a new local folder.

## The Three Areas

| Area | What it holds |
|---|---|
| Working Directory | Your actual files, as you edit them |
| Staging Area (Index) | Changes marked to go into the next commit |
| Repository (`.git`) | Committed history, permanently saved |

## Core Workflow

```bash
git status                    # see what's changed / staged
git add <file>                # stage a specific file
git add .                     # stage everything changed
git commit -m "message"       # save staged changes as a new commit
git log                       # view commit history
git log --oneline --graph     # compact view with branch graph
```

> **Use case scenario:** you fix a bug in `app.py`. `git status` shows it as modified. `git add app.py` stages it. `git commit -m "fix off-by-one error in pagination"` saves a permanent snapshot you can return to later.

## Ignoring Files

`.gitignore` lists file patterns Git should never track (build artifacts, secrets, local config):

```
node_modules/
*.log
.env
```

> **Use case:** prevents committing a `.env` file containing API keys, or a bulky `node_modules/` folder that should be reinstalled, not versioned.

## Undoing Changes (Basic)

```bash
git restore <file>            # discard uncommitted changes to a file
git restore --staged <file>   # unstage a file (keep the edits)
```

> **Tip:** `restore` is the modern, less overloaded replacement for the older `git checkout -- <file>` syntax.

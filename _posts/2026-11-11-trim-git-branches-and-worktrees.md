---
layout: post
title: "Trim git branches and worktrees"
date: 2026-11-11 06:00:00 -0000
categories: engineering git
---

"Anyone's Claude chowing your storage?" The question came up in a team chat recently, and the answer arrived within minutes: watch out for worktrees.

### The problem

AI coding agents such as Claude Code and Codex like to work in [git worktrees](https://git-scm.com/docs/git-worktree). Each session gets its own directory with its own branch, so parallel tasks never trample each other's files. That isolation is great while the work is in progress.

The trouble starts after the pull request merges. The harnesses are sloppy about cleaning up after themselves, so you are left with:

* **A full checkout per worktree.** Every worktree is a complete copy of the working tree. Add `node_modules`, build output and virtualenvs, and each one easily runs to hundreds of megabytes or more.
* **A local branch per worktree.** Git refuses to delete a branch that a worktree has checked out, so the branches pile up too.
* **Branches that look unmerged.** Most teams squash-merge on GitHub. A squash merge creates a new commit on the default branch, so `git branch --merged main` never lists the feature branch, and the usual cleanup one-liners leave it alone.

Run a few agent sessions a day for a few weeks and you have dozens of stale worktrees eating your disk. Some people give up on worktrees altogether just to save space, which throws away the isolation that made them worth using.

### The solution: `git trim`

A colleague shared the script they use, wired up as a git alias that both they and their agents call, and run on a weekly cleanup schedule. It deletes local branches whose work has landed, and first removes any worktree that has them checked out.

A branch counts as **landed** when either:

* `git branch --merged <default branch>` lists it (a merge commit or a fast-forward), or
* GitHub has a **merged pull request** from this repository whose head commit is *exactly* the branch's tip. This is what catches squash merges.

The exact-tip comparison is the clever part. A branch name that was reused after a merge, or a branch that gained new commits after its pull request merged, does not match and is kept.

It is also careful about what it will not touch:

* the main worktree and the branch you are on,
* locked worktrees,
* worktrees with uncommitted or untracked changes.

And it deliberately never runs `git worktree prune`, because that would also drop the entries other tools keep for worktrees whose directory is temporarily missing.

### Install

Save [the script](https://gist.github.com/cynici/9c9fd0fa8f53af21c5e388d753752f1c) as `~/.local/bin/git-trim-branches`, make it executable, and make sure `~/.local/bin` is on your `PATH`:

```bash
chmod +x ~/.local/bin/git-trim-branches
```

Then add the alias to `~/.gitconfig`:

```ini
[alias]
	trim = !git-trim-branches
```

Squash-merge detection needs the [GitHub CLI](https://cli.github.com/) installed and signed in (`gh auth login`). Without it, the script still works but only finds branches that `git branch --merged` can see.

### Usage

Always start with a dry run:

```bash
git trim --dry-run
```

```
would remove worktree /Users/me/src/app/.claude/worktrees/fix-login-a1b2c3
would delete branch claude/fix-login-a1b2c3 (its pull request merged)
kept     claude/new-feature-d4e5f6: its worktree has uncommitted changes (/Users/me/src/app/.claude/worktrees/new-feature-d4e5f6)
git trim: dry run, 1 branch(es) would be removed, 1 kept
```

When the list looks right, run it for real:

```bash
git trim
```

Add `--closed` to also treat pull requests that were closed *without* merging as finished, using the same exact-tip check.

To tell an agent to use it, a line in your `CLAUDE.md` (or equivalent) is enough, for example: *"After a pull request merges, run `git trim` in the repository to remove its worktree and branch."*

### Takeaways

* Agent worktrees are cheap to create and expensive to forget. Clean them up on a schedule, not when the disk is full.
* `git branch --merged` is blind to squash merges. Ask the forge (here, GitHub) instead, and compare exact commits, not just branch names.
* Make the cleanup safe by default: dry run first, and never touch dirty, locked or current worktrees.

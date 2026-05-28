---
name: cleanup-merged-branches
description: Prune local git branches and worktrees whose PRs have been merged into the base branch. Use when the user says "clean up branches", "prune merged branches", "remove merged worktrees", "tidy up the repo", or similar. Handles both regular-merged and squash-merged branches, removes their worktrees first, and preserves unmerged in-progress work.
---

# cleanup-merged-branches

Delete local branches whose work has landed in the base branch (typically `develop`), and remove their worktrees. The reliable signal is **remote-branch deletion**: GitHub deletes the head branch when a PR merges, so any branch whose `origin/<name>` was pruned during fetch is safe to remove — regardless of whether it was merged via merge commit or squash.

## When to use

Trigger phrasings like "clean up my branches", "prune merged branches", "remove old worktrees", "tidy up the repo after merges". Use this skill rather than improvising — branch deletion is destructive and the squash-merge case is easy to get wrong.

## Procedure

### Phase 1 — Survey

Run these in parallel to understand the starting state:

```bash
git status
git branch -vv
git worktree list
```

Identify the **base branch** (usually `develop` per CLAUDE.md; fall back to `main` / `master` if `develop` doesn't exist). Note any branch the user has explicitly told you to keep.

### Phase 2 — Fetch and prune

```bash
git fetch --all --prune
```

The output lists `[deleted] (none) -> origin/<branch>` lines — **these are your delete candidates**. The PR for each was merged (or closed) on the remote.

### Phase 3 — Update the base branch

Switch to the base branch and fast-forward it, so `git branch --merged` reflects the latest state:

```bash
git checkout <base>
git pull --ff-only origin <base>
```

If the current branch is one of the delete candidates, this also gets you off it so it can be deleted.

### Phase 4 — Classify

Run:

```bash
git branch --merged <base>
git branch --no-merged <base>
```

For each delete candidate (branch whose remote was pruned in Phase 2):

- **Appears in `--merged`** → safe `git branch -d` (regular merge — original commits are ancestors of base).
- **Appears in `--no-merged`** → needs `git branch -D` (squash merge — original commits aren't ancestors, but the work is in base under a new SHA).

Branches whose remote was **not** pruned are still active — leave them. Branches with no remote tracking at all (purely local) and not in `--merged` are likely in-progress work — leave them unless the user explicitly named them.

Always keep `<base>`, `master`/`main`, and `staging` regardless of what the lists say.

### Phase 5 — Remove worktrees

Before deleting a branch, remove its worktree (git refuses to delete a checked-out branch). For each delete candidate that appears in `git worktree list`:

```bash
git worktree remove <path>
```

Batch these into a single Bash call chained with `&&` — they're independent and fast.

If `git worktree remove` complains about uncommitted changes, **stop and surface it** — don't pass `--force`. The user needs to decide.

### Phase 6 — Delete branches

Two batched commands:

```bash
git branch -d <merge-merged branches...>
git branch -D <squash-merged branches...>
```

Use `-d` (lowercase) for the `--merged` group so git refuses if anything is unexpectedly unmerged. Use `-D` only for the squash group where you've already confirmed the remote was pruned.

### Phase 7 — Report

Show the final `git branch -vv` and `git worktree list`, and summarize: how many branches/worktrees removed, what was kept and why (base branches, in-progress branches with no remote).

## Safety rules

- **Never** delete `<base>`, `master`/`main`, `staging`, or any branch the user named to keep.
- **Never** force-remove a worktree with uncommitted changes — stop and ask.
- **Never** use `-D` on a branch whose remote wasn't pruned this fetch. The remote-prune signal is what makes `-D` safe; without it you might be deleting genuine unmerged work.
- If `git fetch --prune` reports zero deletions, there's nothing to clean — say so and stop.
- A branch with **no remote tracking** and **not in `--merged`** is in-progress local work. Leave it alone unless the user explicitly asks.

## Edge cases

- **Currently checked out on a doomed branch**: Phase 3 (`git checkout <base>`) handles this. If it fails due to uncommitted changes, stop and surface them.
- **Worktree at the doomed branch is the current session's cwd**: switch the main repo to base via `git -C <main-root> checkout <base>` first, then remove the worktree. (Rare — usually you're in the main repo.)
- **Remote prune deleted a branch that has unpushed local commits ahead of remote**: still safe to delete *if* the PR was merged (squash drops those commits but the work landed). Verify by spot-checking `git log <base> --grep="<branch-name>"` or the PR title; if uncertain, ask.
- **Multiple base branches in play** (monorepo branching off `staging` and `develop`): ask which base to clean against, or run the procedure once per base.

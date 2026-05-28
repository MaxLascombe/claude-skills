---
name: build-feature-worktree
description: Spin up a fresh git branch + worktree for a feature, switch the session into it, and immediately start building. Use when the user describes a feature/fix/change AND wants it built in its own worktree — phrasings like "in a new worktree, build X", "start a worktree and implement Y", "new branch + worktree then add Z", "kick off feature W in its own tree". Creates the branch + worktree AND continues into implementation, rather than stopping after setup.
---

# build-feature-worktree

Create a branch and sibling worktree, switch the session into it with `EnterWorktree`, then build the feature the user described — without stopping after setup.

## When to use

Use this when the user described actual work to do and wants it built in its own worktree. The skill creates the branch + worktree, enters it, and keeps going through implementation.

If the user only wants the branch/worktree scaffolding (no feature to build yet), don't go past Phase 2 — just create the worktree, report the path, and stop.

## Inputs

The user typically provides a **feature description** (e.g. "add a CSV export button to the comps table"). They may also give a branch name and/or a base branch.

- **Branch name** given → use as-is.
- **Only a description** → derive a short kebab-case branch name with a conventional prefix (`feature/`, `fix/`, `chore/`, `refactor/`) and use it directly. Don't pause to confirm the name — just state the branch you chose and proceed.
- **Base branch hint** ("off staging", "from master") → honor it. Default base is `develop`.

## Procedure

### Phase 1 — Create the worktree

Run from inside the current repo. Substitute the actual `BRANCH_NAME` / `BASE_BRANCH` you settled on into these commands.

1. **Resolve paths to the main working tree** (works even when invoked from another worktree):
   ```bash
   MAIN_ROOT="$(git worktree list --porcelain | awk '/^worktree / {print $2; exit}')"
   PARENT_DIR="$(dirname "$MAIN_ROOT")"
   REPO_NAME="$(basename "$MAIN_ROOT")"
   ```

2. **Build the folder slug** (replace `/` with `-`):
   ```bash
   SLUG="${BRANCH_NAME//\//-}"
   WORKTREE_PATH="$PARENT_DIR/$REPO_NAME-$SLUG"
   ```
   If `$WORKTREE_PATH` already exists, stop and surface the conflict — don't clobber it or append suffixes.

3. **Fetch when branching off develop** so the branch starts from the latest remote tip:
   ```bash
   if [ "$BASE_BRANCH" = "develop" ]; then
     git fetch origin develop
     BASE_REF="origin/develop"
   else
     BASE_REF="$BASE_BRANCH"
   fi
   ```
   For non-`develop` bases, use the name as given and ask whether to fetch first.

4. **Verify the branch is free**:
   ```bash
   if git show-ref --verify --quiet "refs/heads/$BRANCH_NAME"; then
     echo "Branch $BRANCH_NAME already exists"; exit 1
   fi
   ```

5. **Create branch + worktree in one shot**:
   ```bash
   git worktree add "$WORKTREE_PATH" -b "$BRANCH_NAME" "$BASE_REF"
   ```

### Phase 2 — Enter the worktree

Switch the session into the new worktree so all subsequent work happens there.

Call the **`EnterWorktree`** tool with the **`path`** parameter set to the absolute `$WORKTREE_PATH` from Phase 1. Because the worktree already exists in `git worktree list`, EnterWorktree switches into it rather than creating a new one.

- Do **not** pass `name` — that would create a second, unrelated worktree.
- Confirm the tool reports the session is now inside the worktree before continuing.

### Phase 3 — Build the feature

Now implement what the user described, working entirely inside the worktree:

1. Briefly restate the feature in your own words so the user can catch a misread early.
2. Explore the relevant code (search, read the files involved) before editing.
3. For a substantial feature, sketch a short plan first; for a small change, go straight to implementing.
4. Make the changes, then run the relevant tests/linters per `CLAUDE.md`.
5. Leave commit/push to the user unless they ask (per repo workflow).

Keep going through implementation — creating the tree is the setup; building the feature is the point.

## Notes & edge cases

- **Already in a worktree session**: `EnterWorktree` refuses to nest. If the session is already in one (from a prior `EnterWorktree` this session), still do the `git worktree add`, but skip `EnterWorktree` — work via absolute paths under `$WORKTREE_PATH`, or ask the user to exit the current worktree first.
- **Uncommitted changes in the current tree**: harmless — `git worktree add` doesn't touch it. No stash needed.
- **ExitWorktree won't remove a path-entered worktree** — intended here; the work should persist. The user keeps the worktree when done.
- **Folder or branch name collision**: stop and report; never auto-rename.
- **Vague description**: derive a branch name and proceed without confirming it; if the *work itself* is ambiguous (scope, approach), clarify that — not the branch name.

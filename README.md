# Claude Skills

Custom skills for [Claude Code](https://claude.com/claude-code). Drop into `~/.claude/skills/` (or symlink) and Claude will pick them up automatically.

## Skills

### [build-feature-worktree](./build-feature-worktree/SKILL.md)

Spin up a fresh git branch + worktree for a feature, switch the session into it, and immediately start building. Triggered by phrasings like "in a new worktree, build X" or "start a worktree and implement Y" — creates the scaffolding *and* continues into implementation rather than stopping after setup.

### [cleanup-merged-branches](./cleanup-merged-branches/SKILL.md)

Prune local git branches and worktrees whose PRs have been merged into the base branch. Triggered by "clean up branches", "prune merged branches", "tidy up the repo", etc. Handles both regular-merge and squash-merge cases by detecting remote-branch deletion, removes worktrees first, and preserves unmerged in-progress work.

## Installation

Clone into your Claude skills directory:

```bash
git clone <repo-url> ~/.claude/skills
```

Or clone elsewhere and symlink individual skills:

```bash
ln -s /path/to/repo/build-feature-worktree ~/.claude/skills/build-feature-worktree
```

Each skill lives in its own directory with a `SKILL.md` file whose frontmatter tells Claude when to invoke it.

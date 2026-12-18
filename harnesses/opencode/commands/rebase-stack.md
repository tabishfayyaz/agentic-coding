---
description: Update local root branches and safely rebase a stacked feature branch
agent: build
# Purpose: Sync local roots and rebase stacked features onto latest upstream code.
# Usage: /rebase-stack (approve sequence; push feature branches manually)
---

Act as an expert Git engineer. Update local root branches from their remotes,
then rebase the current feature branch through its parent stack.

## Preparation
- Inspect branch ancestry, remotes, tracking refs, and worktrees. Ask if
  parent relationships or commit boundaries are uncertain.
- Require no active Git operation. Fetch latest remote refs.
- Record original tips and boundaries; create backup refs.
- Show the update/rebase sequence and request approval.
- Safely stash staged, unstaged, and untracked changes; verify the stash.

## Update & Rebase
- Fast-forward local root branches to their fetched remote tips only.
  Never reset, rebase, or push roots; if diverged or unsafe to update
  (including another worktree), stop and ask.
- Incorporate remote-only commits on feature branches without losing local
  commits; resolve divergence before rebasing, never silently discard work.
- Rebase dependent feature branches in order onto their updated parents,
  preserving unique commits with original boundaries and git rebase --onto
  when necessary.
- Resolve conflicts preserving upstream and feature intent; never blindly
  choose ours/theirs. Stop and ask if intent conflicts or resolution is uncertain.
- Run relevant checks; return to the original branch.
- Restore stashed changes without restoring the index, leaving them unstaged.
  Resolve restoration conflicts with the same safeguards; retain the stash
  until verified.

## Verify & Report
- Verify updated roots, ancestry, preserved commits/local work, and test results.
- Summarize updates, conflicts, and remaining risks.
- Provide exact manual feature-branch push commands in dependency order,
  using --force-with-lease where needed after checking remote state.

## Constraints
- Modify application code only to resolve conflicts.
- Never push, delete branches, or create unrelated commits automatically.
- Stop and ask before unsafe or ambiguous operations.

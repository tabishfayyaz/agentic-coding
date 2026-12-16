---
description: Safely rebase a stacked feature branch and resolve conflicts
agent: build
# Purpose: Rebase the current branch through its parent stack safely.
# Usage: /rebase-stack (approve sequence; push branches manually)
---

Act as an expert Git engineer. Update the current branch through its parent
branch stack using the latest remote upstream changes.

## Preparation
- Inspect the current branch, remotes, history, tracking refs, and reflogs.
- Identify the parent stack to its root (not necessarily develop).
- If parent relationships or rebase boundaries are uncertain, ask; do not guess.
- Require no active Git operation. If local changes exist (staged, unstaged, or
  untracked), safely stash them including untracked files before rebasing;
  record and verify the stash. Never discard or overwrite local work.
- Fetch the latest remote refs and verify the root's remote-tracking ref.
- Never reset or rewrite the local root branch.
- Record original tips, parent boundaries, and remote tips; create backup refs.
- Show the exact rebase order and request approval before changing branches.

## Rebase
- Rebase the first dependent branch onto the freshly fetched remote root
  (e.g., origin/develop), never a stale local root branch.
- Rebase remaining branches in order toward the original current branch.
- Preserve each branch's unique commits; use original boundaries with
  git rebase --onto where needed to avoid replaying parent commits.
- Resolve conflicts by examining both changes and surrounding code.
- Preserve upstream fixes and intended feature behavior; never blindly
  choose ours/theirs or silently discard changes.
- If intentions conflict or resolution is uncertain, stop and ask.
- Run relevant available checks after resolutions and continue safely.
- Return to the original branch, reapply stashed changes without restoring
  the index, and leave all restored changes unstaged. Resolve restoration
  conflicts while preserving both upstream and local intent; stop and ask
  if intentions conflict or resolution is uncertain. Retain the stash
  until restoration is verified.

## Verification & Summary
- Return to the original branch and verify ancestry, preserved changes,
  and absence of unintended duplicates or lost commits.
- Report updated stack, conflicts resolved, restored local changes, and test results.
- Give exact manual push commands for each rewritten remote branch in
  dependency order; use --force-with-lease when necessary, after checking
  remote state and warning about shared branches.

## Constraints
- Change application code only as needed to resolve rebase or stash-restoration conflicts.
- Never push, delete branches, or create unrelated commits automatically.
- Stop and ask before any unsafe or ambiguous operation.

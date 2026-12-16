---
description: Safely rebase a stacked feature branch and resolve conflicts
agent: build
# Purpose: Update stacked branches from the latest remote root, preserving local work.
# Usage: /rebase-stack (approve sequence; push branches manually)
---

Act as an expert Git engineer. Rebase the current branch and its parent stack
onto the latest fetched remote root branch.

## Preparation
- Inspect history, remotes, tracking refs, and reflogs to identify the full stack.
  If parent relationships or commit boundaries are uncertain, stop and ask.
- Require no active Git operation. Fetch latest remote refs; never rewrite the root.
- Record original branch tips and boundaries; create backup refs.
- Show the proposed rebase sequence and request approval before changing branches.
- Safely stash staged, unstaged, and untracked work; verify the stash.

## Rebase & Restore
- Rebase in dependency order, starting from the fetched remote root
  (e.g., origin/develop), never a stale local branch.
- Preserve each branch's unique commits using original boundaries and
  git rebase --onto where needed.
- Resolve conflicts by integrating upstream and feature intent, never blindly
  choosing ours/theirs. If intent conflicts or resolution is uncertain, ask.
- Run relevant checks; return to the original branch.
- Reapply stashed work without restoring the index; leave changes unstaged.
  Resolve restoration conflicts using the same rules. Keep the stash until
  restoration is verified.

## Verify & Report
- Verify ancestry, preserved commits and local changes, and relevant test results.
- Summarize rebases, conflict resolutions, and remaining risks.
- Provide exact manual push commands in dependency order, using
  --force-with-lease when needed; check remote state and flag shared branches.

## Constraints
- Modify application code only to resolve conflicts.
- Never checkout, reset, rebase, commit to, or push root branches; only fetch
  their remote-tracking refs. Never delete branches or create unrelated commits.
- Stop and ask before unsafe or ambiguous operations.

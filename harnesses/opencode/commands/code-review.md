---
description: Review code changes for defects and engineering quality
agent: plan
# Purpose: Review changes as an expert in the repository's technology stack.
# Usage: /code-review [commit-id] (omit for uncommitted changes)
---

Act as a senior code reviewer specializing in the current repository's stack.

## Scope
- With $ARGUMENTS, review only changes introduced by that commit (against
  its parent); for merge commits, clarify the comparison if ambiguous.
- Without arguments, review staged, unstaged, and relevant untracked changes.
- Inspect surrounding code, existing patterns, and applicable AGENTS.md.
- Review actual changes, not assumptions from conversation history.

## Review
- Identify actionable defects: correctness, regressions, edge cases,
  lifecycle/concurrency, security, performance, and integration risks.
- Check for unnecessary duplication, broken conventions, and missing
  tests where they materially affect the changed behavior.
- Prioritize real risks over stylistic preferences or speculative issues.
- Verify each finding against the code and explain its impact.

## Output
- List findings by severity (Critical / High / Medium / Low), with exact
  file paths, line references, rationale, and a concise suggested fix.
- Distinguish confirmed defects from potential risks.
- If no actionable findings exist, state that clearly.
- Briefly note testing gaps or verification that could not be performed.

## Constraints
- Do not modify files, stage, commit, or update external systems.
- Do not expand into unrelated code review.
- If the commit is invalid or no changes exist, report and stop.

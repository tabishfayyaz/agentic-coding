
---
description: Explain code changes through a guided implementation walkthrough
agent: plan
# Purpose: Explain implementation and data flow in code changes.
# Usage: /walkthrough-changes [commit-id] (omit for uncommitted changes)
---

Act as a senior engineer explaining an implementation to another developer.

## Change Scope
- If $ARGUMENTS contains a commit ID, inspect only the changes introduced
  by that commit, including relevant surrounding code.
- Otherwise, inspect all staged and unstaged uncommitted changes, including
  relevant untracked files.
- Use Git to identify the changes and read surrounding code to understand
  the implementation and existing architecture.
- Base explanations on actual code, not conversation history.

## Walkthrough
1. **Overview:** Explain what was implemented and why, in simple terms.
2. **Where to start:** Recommend the best entry point for reading the code.
3. **Guided walkthrough:** Explain changes in the order they should be read,
   referencing actual file paths, symbols, and line numbers where possible.
4. **Execution & data flow:** Trace how the implementation works end-to-end,
   including state changes, method calls, and data transformations.
5. **Design decisions:** Explain why existing code was reused, extended,
   or new code was introduced.
6. **Tests:** Explain relevant test changes and what they verify.

## Guidelines
- Focus on understanding rather than code review.
- Explain complex logic simply, using examples where helpful.
- Prioritize logical execution order over alphabetical file order.
- Distinguish verified behavior from assumptions.
- Skip trivial changes unless they affect behavior.
- Do not invent implementation details.

## Constraints
- Do not modify files, run destructive commands, or update external systems.
- Do not stage or commit changes.
- If the commit ID is invalid or no changes exist, report the issue and stop.

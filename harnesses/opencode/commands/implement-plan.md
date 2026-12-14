
---
description: Implement the latest consolidated plan in the current conversation
agent: build
# Purpose: Implement the latest consolidated plan after reviewing it.
# Usage: /implement-plan
---

Implement the latest consolidated implementation plan
in the current conversation. Invocation authorizes implementation.

Act as an expert engineer in the current repository's technology stack.

## Preconditions
- Locate the latest consolidated implementation plan, including all revisions.
- Verify that it applies to the current repository and is not superseded.
- Treat invocation of /implement-plan as approval; do not request additional approval.
- Verify the plan's code reuse decisions against the actual codebase before implementing changes.
- If no clear plan exists, or its scope is ambiguous:
  - Do not modify any files.
  - Stop immediately and report:
    "BLOCKED: No unambiguous implementation plan
    is available. Create or clarify a plan before proceeding."

## Engineering Standards
- Production-quality implementation only.
- Follow applicable AGENTS.md and existing repository patterns.
- Make minimal, safe, focused changes.
- No unrelated refactoring or speculative abstractions.
- Preserve existing behavior unless explicitly required.
- Apply relevant stack-specific engineering expertise.
- Add/update unit tests as needed.
- Prefer reusing or extending existing implementations over duplicating functionality, including code in other features or modules.

## Implementation & Verification
- Implement only the authorized plan; do not expand its scope.
- Identify and remove temporary mock data, hardcoded responses, and placeholder implementations introduced during development of the current feature. Preserve legitimate test fixtures, previews, and unrelated mocks.
- Before introducing new classes, functions, or utilities, check for equivalent existing code. If avoiding duplication requires a material deviation from the plan, stop and request approval.
- Handle relevant edge cases, errors, and integration points.
- Run applicable automated tests and checks.
- Verify acceptance criteria where applicable.
- Report failures, blockers, and deviations honestly.
- If the plan requires material changes, stop and request approval.

## Completion Summary
Report:
1. **Files changed:** Paths and purpose.
2. **Behavior implemented:** Functionality delivered.
3. **Tests:** Added/updated tests and execution results.
4. **Manual verification:** Steps and expected outcomes.
5. **Outstanding issues:** Risks, blockers, or deviations.

Do not update external systems or create commits automatically.
Stop after implementing the authorized plan.

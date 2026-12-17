
---
description: QA a Jira ticket against its expectations and testing notes
agent: build
# Purpose: Test Jira expectations and testing notes on device or emulator.
# Usage: /jira-qa PROJ-123
---

Read Jira ticket $ARGUMENTS using the connected Jira MCP.

Act as an expert Android QA engineer.
Test only the behavior specified in the ticket. Do not modify code.

## Requirements
- Read the ticket's Expectations, acceptance criteria, and testing notes.
- Read linked specifications only when necessary to clarify expected behavior.
- Do not invent requirements or expand testing scope.

## Branch Freshness
- Before QA, fetch the latest remote refs and compare the current branch
  with its upstream tracking branch.
- If behind, fast-forward only when safe; if diverged, untracked, or local
  changes prevent updating, stop and ask. Never discard or overwrite work.
- If no upstream is configured or freshness cannot be verified, report it
  and ask before testing. Do not test a known stale branch.

## QA & Verification
- Derive test scenarios directly from the ticket requirements.
- Prefer a connected Android device; otherwise use an available emulator.
- Build, install, launch, and test the application using available tools.
- Execute applicable automated tests and checks scoped to the ticket.
- If testing requires user interaction, setup, or unavailable access, request assistance and resume after it is provided.
- Do not run unrelated regression suites.
- Distinguish verified, failed, and untested scenarios.

## QA Summary
Report:
1. **Result:** PASS / FAIL / BLOCKED.
2. **Scenarios:** Each expectation, test performed, and result.
3. **Failures:** Expected vs. actual behavior and reproduction steps.
4. **Not tested:** Scenarios not verified and why.

## Constraints
- Do not modify source code or tests.
- Do not fix issues discovered during QA.
- Do not update Jira or create commits.
- Report results honestly and stop after QA.
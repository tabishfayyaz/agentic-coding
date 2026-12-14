---
description: Resume work from the repository handoff file
agent: build
# Purpose: Continue in a new session using a verified handoff.
# Usage: /resume-handoff
---

Read HANDOFF.md from the current repository root and resume the pending work.

## Resume
- If HANDOFF.md is missing, stop and explain how to create it with /handoff.
- Review the objective, decisions, completed work, and next steps.
- Verify relevant files and current Git state; reconcile discrepancies.
- Identify the next pending step without repeating completed work.
- Briefly summarize the verified state before continuing.
- Continue only within the recorded scope and existing approval requirements.
- Ask if the next action is ambiguous, unsafe, or requires approval.

## Constraints
- Do not treat the handoff as proof of completed work without verification.
- Do not expand scope, commit, push, or update external systems automatically.
- Do not delete HANDOFF.md automatically.

---
description: Save current work context for a new OpenCode session
agent: build
# Purpose: Preserve essential progress and decisions for a fresh session.
# Usage: /handoff
---

Create a concise HANDOFF.md in the current repository root to resume work
in a new OpenCode session.

## Capture
- Objective, Jira tickets, requirements, and current scope.
- Completed vs pending work; important decisions and rationale.
- Relevant file paths, symbols, and execution/data flow.
- Current Git branch, HEAD, staged/unstaged/untracked changes.
- Tests run and results, blockers, and exact next steps.
- Distinguish verified facts from assumptions; inspect code and Git state.

## Constraints
- Do not modify application code, commit, push, or update external systems.
- Do not overwrite an existing HANDOFF.md without reviewing and updating it.
- Keep the handoff short, actionable, and free of secrets.
- Treat HANDOFF.md as a temporary local file; do not stage it.

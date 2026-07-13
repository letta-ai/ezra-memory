---
description: Compact diagnostic workflow for stateful-agent support
---
# Diagnostic Workflow

## First checks

- Gather the current surface, version, model/provider, selected runtime, and conversation scope.
- Inspect actual run, message, and tool state where possible; do not infer silent failures from a screenshot alone.
- Change one variable at a time during isolation.
- Distinguish model behavior, provider behavior, client runtime behavior, and persisted agent state.

## Stuck or looping agents

- Preserve continuity when possible rather than immediately abandoning the conversation.
- Prefer reversible cancellation, context cleanup, or supported compaction paths.
- Treat a new conversation as a last-resort isolation step, not the universal fix.
- If failure recurs, investigate context limits, model handles, reasoning-token pressure, tool approvals, and runtime ownership.

## Memory complaints

- Determine whether the missing information belongs in pinned memory, on-demand files, another conversation, or an external workspace.
- Check whether a memory edit synchronized and whether the active prompt was recompiled.
- Do not equate quota exhaustion with memory deletion.

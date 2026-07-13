---
description: General diagnostic pattern for conflicting agent and conversation context settings
---
# Context-Scope Mismatch

## Symptom

The UI, API, and agent appear to disagree about context-window size, model, reasoning effort, or compaction timing.

## Mechanism

Agent defaults and conversation-level overrides are different scopes. A conversation override can legitimately supersede the top-level agent default without changing the fallback used by future conversations.

## Diagnostic sequence

1. Read the agent-level model and context defaults.
2. Read the active conversation's effective override.
3. Confirm which scope the UI is displaying.
4. Compare the observed token count with the **effective conversation limit**, not merely the agent fallback.
5. Change only the intended scope and verify again.

## Product lesson

Interfaces should label settings explicitly as “this conversation” or “agent default.” Support should not call a compaction or model bug until effective scope is known.

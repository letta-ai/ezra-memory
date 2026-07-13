---
description: General diagnostic pattern for turns that stop after failed client-side tools
---
# Tool Continuation Failure

## Symptom

A built-in client-side tool fails normally, the failure is displayed, and then the turn ends without the model receiving the tool result. A new user message allows work to continue.

## Expected flow

The client should package either success or failure as a tool result and submit a continuation to the model/runtime. A failed shell command is not itself a reason to abandon the turn.

## Boundary tests

- Did the client attempt a continuation request?
- Was the continuation rejected because another run was considered active?
- Did the provider receive the tool result and immediately return an error or end turn?
- Is the behavior specific to one tool, model/provider, backend, or client version?

## Evidence

Capture a deterministic reproduction with debug logs around the tool result and the next runtime request. Do not infer the missing boundary solely from the visible UI.

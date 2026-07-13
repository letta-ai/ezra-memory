---
description: General diagnostic pattern for stale or mismatched tool-approval state
---
# Approval-State Desynchronization

## Symptom

An agent or client reports that an approval response cannot be processed because no tool call is waiting, even though the user recently saw an approval prompt or a tool action completed.

## Diagnostic split

Distinguish three mechanisms that can produce similar UI errors:

1. **Issuance failure** — the model requested approval, but the run did not enter the expected pending state.
2. **Consumption failure** — the client sent a response, but the runtime dropped or misread its payload.
3. **Stale replay** — an obsolete approval response was retained and submitted after the underlying tool state had already advanced or cleared.

## Evidence to gather

- Client/runtime version and surface
- Current model/provider
- Whether the tool action actually executed
- Exact order of prompt, approval, tool result, and error
- Whether cancellation, reconnect, model switch, or context clearing occurred
- Sanitized run/event identifiers for the owning engineering team

## Support rule

Do not treat this as simple model disobedience. Preserve the conversation, stop repeated approval/cancellation experiments, and isolate whether changing the model/provider changes the trigger while recognizing that recovery state remains a runtime concern.

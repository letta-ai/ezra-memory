---
description: General diagnostic pattern for separating provider incidents from Letta integration failures
---
# Provider Isolation

## Goal

Determine whether a model failure belongs to credentials, provider entitlement, the upstream endpoint, model-specific streaming behavior, or Letta's integration layer.

## Controlled comparison

Keep constant:

- Account/key
- Endpoint and backend
- Agent/conversation
- Client/runtime version
- Prompt and tool surface

Change one model or provider route at a time. A working sibling model can rule out generic authentication while leaving model-specific endpoint or parser behavior unresolved.

## Decisive evidence

Compare the failing Letta request with a minimal direct request to the provider using the same endpoint/model and safe test input. Redact credentials and private prompts.

## Support rule

Do not attribute a failure to Letta or the provider solely because switching models fixed it. State the isolated facts and the remaining boundary.

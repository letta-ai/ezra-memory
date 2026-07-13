---
description: General diagnostic pattern for channel and schedule behavior split across runtimes
---
# Channel and Runtime Ownership

## Symptom

Scheduled or inbound channel work runs, but channel-specific tools are absent, delivery goes to the wrong environment, or two listeners appear to race.

## Core mechanism

Channel adapters and some tool surfaces are process-local. Correct behavior depends on the relevant agent, conversation route, adapter, and scheduler being owned by the expected active runtime.

## Diagnostic order

1. Enumerate active desktop, CLI, remote, and service listeners.
2. Identify which process owns the bot/account token.
3. Compare the scheduled conversation with the enabled channel route.
4. Check which runtime owns the scheduler lease.
5. Verify the selected device/environment is online.

## Support rule

Prefer one active owner for each bot/account and collapse related scheduling plus channel adapters into one runtime when possible. Do not diagnose an absent channel tool as prompting failure before checking route and process scope.

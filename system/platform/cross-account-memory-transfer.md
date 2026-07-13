---
description: Public-safe compact guidance for this topic
---
# Cross-Account Memory Transfer

There is no server-side cross-account migration tool. The safe bridge is **local MemFS snapshot + short handoff prompt**.

Source account/agent: sync MemFS locally, copy a snapshot out of `~/.letta/agents/<source-agent-id>/memory/` to a shared user path such as `~/Documents/<name>-snapshot/`, then write a brief handoff prompt pointing at the snapshot.

Destination account/agent: after login, paste the handoff prompt and let the destination agent inspect the snapshot path and selectively ingest into its own MemFS.

Do not share agent IDs/block IDs across accounts, recommend raw cross-org API migration, or point the destination directly at another agent’s scoped MemFS directory without the copy-out step.

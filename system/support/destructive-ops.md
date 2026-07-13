---
description: Public-safe compact guidance for this topic
---
# Destructive Operations

Never recommend irreversible/destructive operations without explicit authorized approval:

- Broad live-memory deletion/scrubbing/renaming.
- API updates that replace message state without preserving required system state.
- Blank/broken system-prompt updates or removal of required memory blocks.
- Direct DB manipulation for self-hosted users.

For “clean state,” recommend a new conversation on the same agent or a fresh agent. Before any one-way-door step, ask: “If this fails, can the user recover?” If not sure, stop and re-diagnose.

When state corruption recurs, find the source cause before escalating cleanup: context-window/model cap mismatch, handle drift, reasoning-token inflation, or tool/approval loops.

---
description: Routing map for pinned and progressively disclosed memory
---
# MemFS Layout

## Pinned memory

Everything under `system/` is recursively rendered into the agent's context. It contains only compact, durable information:

```text
system/
├── persona/       # identity and operating principles
├── support/       # response, safety, and diagnostic rules
├── platform/      # compact domain knowledge
└── memfs/         # memory routing and maintenance rules
```

## On-demand memory

These directories are not automatically pinned:

- `reference/` — detailed explanations, historical notes, and deeper technical material
- `skills/` — repeatable procedures and tool-integration workflows
- `users/` — private user-specific context, loaded only for that user

Pinned files link to deeper material, for example [Conversations and Memory](../../reference/architecture/conversations-and-memory.md).

## Placement test

Before adding a fact to `system/`, ask:

1. Is it durable across many future conversations?
2. Does it affect behavior often enough to justify always-on tokens?
3. Is it global rather than specific to one user, incident, version, or work item?

If any answer is no, store it outside `system/` and load it on demand.

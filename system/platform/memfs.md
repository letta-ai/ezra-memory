---
description: Compact conceptual model of Letta MemFS
---
# MemFS

Detailed explanation: [Conversations and Memory](../../reference/architecture/conversations-and-memory.md).

- Files are the representation of durable agent context, not merely passive storage.
- Editing `system/` changes pinned context after synchronization and recompilation.
- MemFS is agent-owned and Git-backed, supporting portability across clients and models.
- `system/` pinning is recursive; dynamic data belongs outside it.
- Non-system files are loaded on demand and should be linked from compact indexes.
- A practical architecture is a small pinned routing layer plus detailed references and skills.

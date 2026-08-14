---
description: Public-safe compact guidance for this topic
---
# Memory

- Memory blocks still exist; 5–15 core blocks is practical, 20+ suggests archival/progressive storage.
- Memory mutation tools (`core_memory_replace`, `core_memory_append`) are deprecated in favor of MemFS filesystem edits for Letta Code-style agents.
- Archival search/insert and conversation/recall search are **not** deprecated; they are separate from MemFS.
- Letta Code does not bundle or attach `archival_memory_search` / `archival_memory_insert` by default; its default recall path is MemFS plus message search/recall. On a Letta API/Cloud-backed agent, these remain attachable server tools when the backend exposes Archives/passages. Enabling MemFS detaches block-mutating server memory tools, not archival tools. Pure Local backend does not gain the archival service merely by attaching a tool name.
- Current server prompt compilation enumerates every distinct tag from the agent's default attached Archive in `<memory_metadata>` (`Available archival memory tags: ...`). The query and rendered list have no cap, pagination, or disable flag in current public source. Current archival tool schema uses generic `array<string>`, not a dynamic enum, but the prompt-token risk remains. Keep Archive tags to a bounded low-cardinality allowlist; never use per-item IDs/URLs/free-form values as tags. Large passage count alone adds only the numeric count to context; passage contents remain out-of-context until retrieved.
- Current message search indexes ordinary textual tool results. Cloud and Local render matching tool activity differently, so recall may need message-list context expansion to expose the actual tool return. Binary media is not automatically captioned; persist a textual caption and stable asset ID.
- Shared memory repositories and shared memory blocks are distinct. Repositories provide git-backed working context for multiple cloud-hosted agents; blocks remain small in-context values that can be attached to more than one agent. Clarify which meaning a user intends before choosing an API or migration path.
- Cross-conversation knowledge gaps are partly intentional for prefix caching, efficiency, speed, and parallelism. Use durable memory, recall/search, stable channel/conversation routing, and explicit project notes rather than expecting every recent message in every window to be injected.
- Conversation-history scale is a rough age/history proxy, not a context-window or memory-quality metric.

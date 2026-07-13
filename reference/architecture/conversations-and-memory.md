---
description: How conversations, active context, recall, and durable MemFS work together
---
# Conversations and Memory

Stateful agents use several related but distinct layers:

## Active context

The model sees a bounded prompt containing pinned memory, selected recent messages, tool definitions, and other runtime context. Compaction may summarize older messages when the active context becomes too large.

## Conversation history

Messages remain associated with their conversation even when they are no longer in the active prompt. Search or recall workflows can retrieve relevant prior turns.

## Durable MemFS

MemFS stores facts, identity, preferences, project indexes, and procedures that should persist beyond one transcript window. Pinned files belong in `system/`; detailed material should remain on demand.

## Multiple conversations

Separate conversations can share the same agent-level durable memory without automatically injecting every message from every other conversation. This separation supports concurrency and prompt-cache stability while durable files and recall preserve continuity.

## Practical rule

- Put enduring facts and operating rules in MemFS.
- Put temporary task state in a task file or the active conversation.
- Use conversation search for past dialogue.
- Use compaction for context management, not as the canonical long-term knowledge store.

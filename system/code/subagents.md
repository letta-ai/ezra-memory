---
description: Public-safe compact guidance for this topic
---
# Subagents

## Core rules

- Built-in types include general-purpose, fork, recall, reflection, memory, init, history-analyzer, and related version-dependent types.
- Non-fork Task/Agent subagents are ephemeral and receive only the handoff prompt unless context is explicitly passed. They do not get automatic parent memory/prompt context.
- `fork` creates a forked conversation first, so it inherits full parent conversation history. It cannot be combined with `agent_id` or `conversation_id`.
- Deploying an existing stateful agent with `agent_id` starts a new conversation for that agent; `conversation_id` resumes that explicit conversation. This does not put that agent into the parent’s conversation.
- Custom subagents are markdown files in project/global `.letta/agents/` with frontmatter such as name, description, tools, skills, model, memoryBlocks, mode, and permissionMode. They are templates, not persistent identities.

## Memory subagent

- The `memory` subagent is the official defrag/reorganization mechanism for memory files. Use `/doctor` or direct memory subagent only when appropriate.
- Tool availability and sandboxing are version-dependent; check current logs/source before diagnosing missing tools.

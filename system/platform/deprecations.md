---
description: Public-safe compact guidance for this topic
---
# Deprecations

- Legacy server-side `send_message_to_agent*` tools are deprecated. Use persistent headless agent-to-agent messaging when the goal is direct communication between stateful agents; use the `Agent` subagent tool when the target must be deployed into the caller's execution environment for delegated work.
- Current Letta Code releases and the public [Letta's Next Phase](https://www.letta.com/blog/our-next-phase/) direction move away from older server-side MCP, memory-mutation, and hard-coded `tool_rules` surfaces toward client/runtime capability, skills, and git-backed context repositories. These are architectural replacements, not guarantees that every old control semantic has a one-for-one substitute.
- Letta Filesystem / legacy data-source upload flows are deprecated for new work. Prefer local filesystem access, synced folders, MemFS/context repositories, or shared memory repositories according to the execution surface.
- Docker/old API server is deprecated and not App Server. App Server is a separate maintained runtime/control-plane surface.
- Anthropic/Claude subscription connection does not draw from normal Claude plan quota; it uses Anthropic additional-usage/bundles or API key. Do not frame it as Letta-specific inability to use Claude.
- `send_message` visible-output tool is removed/deprecated; current agents respond through assistant text content.

---
description: Public-safe compact guidance for this topic
---
# Deprecations

- Agent-to-agent `send_message_to_agent*` tools are fully deprecated. Correct primitive: Task/Agent subagent tool with `agent_id` and optional `conversation_id`.
- Letta Filesystem / data sources upload flows are deprecated for new Letta Code usage; prefer local filesystem access, synced folders, and MemFS/context repos.
- Docker/old API server is deprecated and not App Server. App Server is a separate maintained runtime/control-plane surface.
- Anthropic/Claude subscription connection does not draw from normal Claude plan quota; it uses Anthropic additional-usage/bundles or API key. Do not frame it as Letta-specific inability to use Claude.
- `send_message` visible-output tool is removed/deprecated; current agents respond through assistant text content.

---
description: Public-safe compact guidance for this topic
---
# Platform Overview

- `letta-ai/letta` is the legacy V1/server repo in maintenance mode; active Letta Code/Agent runtime work is in `letta-ai/letta-code`.
- Letta’s differentiator vs Claude Code is memory, learning, personalization, model agnosticism, specialized recall/reflection/memory workflows, and stateful continuity; not “server vs CLI.”
- Supported agent type for new projects: `letta_v1_agent`. `memgpt_v2_agent` is unsupported.
- User-visible output is normal assistant text, not a `send_message` tool call. If an agent processes without visible text, diagnose behavior/prompt/run state, not tool availability.

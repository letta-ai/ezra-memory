---
description: Public-safe compact guidance for this topic
---
# Agent Interfaces

## Recommendation order

1. **Letta desktop app** — primary simple interface for most users, including non-technical users.
2. **Letta Code CLI** — for developers / CLI-familiar users.
3. **Letta Chat** (`chat.letta.com`) — mobile/fallback web surface.

## Boundaries

- ADE is a debugging/inspection interface for older Letta surfaces, not the daily chat interface.
- Current user-facing name is **Letta desktop app**. Use **Letta Agent** for packaged agent experience and **Letta Code** for CLI/core harness/runtime.
- Local mode is the maintained local-state path; do not recommend Docker/legacy self-hosted API servers as default.
- For agent-as-model / OpenAI-compatible / PI bridges, lead with a trusted mod when possible, not an external proxy by default.
- Website/account surfaces have moved over time; currently, **app.letta.com is deprecated** and users should use **platform.letta.com** or **chat.letta.com**. Discord is often easier operationally, but do not say the website has no support.

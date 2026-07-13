---
description: Public-safe compact guidance for this topic
---
# Embedded Local Backend / Local Mode

## Canonical support framing

- Current maintained local-state path is **Letta Code Local mode**: an embedded Letta-compatible backend inside Letta Code. Agent state, conversations, memory, and provider connections live on the user's machine.
- **Constellation** is the cloud-managed state layer for cross-device access, chat.letta.com, remotes, cloud sandboxes, secrets, API access, and Channels coordination.
- Local mode controls **where state lives**; it does not make inference local by itself. For local inference, connect Ollama, LM Studio, llama.cpp, or another local provider.
- Do **not** recommend Docker/legacy OSS API server paths. If users explicitly ask about Docker, say it is not supported/actively maintained for Letta Code and redirect to Local mode, Constellation, or documented `letta server` remotes.

## Common gotchas to recognize

- Local state path: `~/.letta/lc-local-backend`; local MemFS path: `~/.letta/lc-local-backend/memfs/<agent-id>/memory`.
- `--backend local` is not a `LETTA_BASE_URL` value. Local Channels/listener behavior is version-sensitive; verify current CLI/source before exact commands.
- Local/server/channel processes must have the same provider env vars, HOME, PATH, and channel config as the working interactive session.
- Slow local models can hit provider timeouts, prompt-cache churn, and conversation/model override bugs.

---
description: Public-safe compact guidance for this topic
---
# SDK & API Shape

## API keys

- Current key-management surfaces: **platform.letta.com** or **chat.letta.com**. Current guidance says **app.letta.com is deprecated**; do not point users there for `LETTA_API_KEY` unless current docs/team guidance changes.

## V1 SDK / API basics

- Python SDK import is `from letta_client import Letta`; auth uses `api_key`.
- `client.blocks.update()` updates standalone blocks; `client.agents.blocks.update()` updates agent-scoped blocks; `client.agents.update()` updates agent config.
- `agents.messages.create()` can return non-streaming with `streaming=False`; `conversations.messages.create()` returns a stream.

## Agent SDK / App Server

- Greenfield TypeScript package: `@letta-ai/letta-agent-sdk`; import `LettaAgentClient`. Older `@letta-ai/letta-code-sdk` is deprecated/renamed.
- Agent SDK package and permission-mode names are version-sensitive; ask/check installed package before correcting user code.
- In published Agent SDK `0.2.6`, non-default Cloud conversations use conversation-scoped managed sandboxes when supported, `sandbox.terminateOnClose` defaults to `false`, and an expired sandbox raises `CloudManagedSandboxExpiredError` before the next input so callers can open a new session for the same conversation and retry the unsent turn. The Jul 11 docs page still incorrectly says the default is `true`; prefer installed package behavior until docs catch up.
- Remote SDK sessions use App Server websockets. Serverless callers should keep a long-lived controller/worker near App Server for websocket/session affinity and per-runtime locks.

## PATCH shape

- Do not PATCH deprecated `llm_config`; use top-level fields.
- Context window: top-level `context_window_limit`.
- Model: top-level `model`.
- Provider-specific settings: top-level `model_settings`.
- Compaction: top-level `compaction_settings`.
- Deprecated top-level fields include `parallel_tool_calls`, `reasoning`, `response_format`, `max_tokens`, `source_ids`, and `tool_exec_environment_variables`.

## Tool surfaces nuance

- Persisted conversation records do not expose stored per-conversation `tool_ids`.
- Request-scoped client tools are possible via `client_tools`; Letta Code/Agent can also dynamically filter client-side tools through mods.

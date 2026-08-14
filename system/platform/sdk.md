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
- Agent SDK package, permission modes, transports, and exact Letta Code pins are version-sensitive; check the installed package before correcting user code.
- Agent SDK `0.5.0+` Local/App Server clients use one bidirectional socket. Legacy split control/stream clients are incompatible with that protocol generation.
- Newer Agent SDK releases expose session-scoped tool, skill-source, repository, MCP, and stateless options as temporary runtime surfaces. Do not assume they mutate the agent's persisted defaults; verify the exact installed package contract.
- Agent SDK `0.7.x` adds caller-supplied operation IDs and a transcript accumulator for reconciling optimistic live events with server history. Reuse a stable operation ID for retries of the same logical input instead of resubmitting indistinguishable turns.
- A package dependency does not install or negotiate its Letta Code version into a selected Cloud sandbox. Use behavioral capability checks rather than inferring the hosted runtime from the SDK version.
- Remote SDK sessions use App Server websockets. Serverless callers should keep a long-lived controller/worker near App Server for websocket/session affinity and per-runtime locks.
- Portable browser and React Native clients exist, but an organization-wide Letta credential must not be shipped in client code. Multi-user products should use their own application authentication and keep the Letta credential on a backend unless a documented user-scoped token flow is available.
- For raw App Server clients, register event handlers before sending input, keep the socket open, and derive progress/completion from streamed and terminal events. This is distinct from higher-level SDK prompt conveniences.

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

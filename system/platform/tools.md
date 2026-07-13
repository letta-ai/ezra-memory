---
description: Public-safe compact guidance for this topic
---
# Tools

## Default recommendation

- For Letta Code / Letta Agent users, prefer **skills** and **mods/client-runtime tools** over custom server-side tools.
- Server-side custom tools attached in Cloud/ADE are not the right path for Letta Code agents. `web_search` and `fetch_webpage` are special Letta-provided exceptions; do not generalize from them.
- Do not encourage `run_code` or deprecated `send_message`; detach legacy/custom server-side tools from Letta Code agents when they confuse execution routing.
- Custom server-side tools, when genuinely needed for direct API agents, require imports inside the function, `os.getenv()` for secrets, and should treat `client` as pre-injected in Cloud.

## Skills, mods, MCP

- Skills are client-side procedural memory; no “server-side skills.” Stuffing skill-like instructions into memory blocks is an anti-pattern.
- Mods are trusted local code for Letta Code: tools, slash commands, panels/statusline, lifecycle hooks, local provider adapters, and PI/OpenAI-compatible bridges. Verify installed version and use `creating-mods` before exact APIs.
- Current Letta Code has native Constellation/API-backed MCP management through `/mcp`, including add, attach/detach, refresh, and an OAuth connect flow. The current CLI accepts `http`, `sse`, and `stdio` server definitions, while Local backend MCP management is explicitly unsupported as of `0.28.4`. The bundled `converting-mcps-to-skills` text that says Letta Code is not an MCP client is stale relative to this implementation. Skills remain preferable when a capability can be expressed as editable procedural knowledge or a thin CLI/API wrapper; MCP is appropriate for an existing MCP service/tool surface. Verify installed version/backend before exact setup instructions.

## Models / providers

- Default context around 128k is normal for coding agents; do not recommend 32k for serious work.
- OpenAI-compatible BYOK/provider setup is available in the web UI in the current web UI: `chat.letta.com` → bottom-left account menu → Models → Add LLM key → OpenAI-Compatible. It uses an OpenAI-compatible Chat Completions endpoint and discovers models from `/models`; warn users to connect only trusted endpoints because prompts/messages/tool schemas/tool results are sent there.
- Letta Code CLI `0.28.0+` publicly added OpenAI-compatible provider connection support to the connect-provider flow, including base URL handling. Verify installed version and current `letta connect --help` before giving exact flags.
- Local/custom provider mods are Local-mode/local-agent only; they do not register providers for Constellation/Cloud agents.
- For OpenAI-compatible local/agent-as-model bridges, lead with a trusted mod rather than an external proxy when the installed mod surface supports it.
- Open WebUI/OpenAI-compatible completions are a poor long-term fit for stateful Letta agents; ask the user’s objective before suggesting any adapter.

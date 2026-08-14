---
description: Public-safe compact guidance for this topic
---
# Tools

## Default recommendation

- For Letta Code / Letta Agent users, prefer **skills** and **mods/client-runtime tools** over custom server-side tools.
- Letta Code normally executes tools through its client/runtime harness. Server-side custom tools attached through other Cloud interfaces are a different surface and can confuse execution routing; for Letta Code agents, prefer client/runtime tools or mods for executable capability and skills for reusable procedures. `web_search` and `fetch_webpage` are special Letta-provided exceptions; do not generalize from them.
- Do not encourage `run_code` or deprecated `send_message`; detach legacy/custom server-side tools from Letta Code agents when they confuse execution routing.
- Custom server-side tools, when genuinely needed for direct API agents, require imports inside the function, `os.getenv()` for secrets, and should treat `client` as pre-injected in Cloud.

## Skills, mods, MCP

- Skills are client-side procedural memory; no “server-side skills.” Stuffing skill-like instructions into memory blocks is an anti-pattern.
- Mods are trusted local code for Letta Code: tools, slash commands, panels/statusline, lifecycle hooks, local provider adapters, and PI/OpenAI-compatible bridges. Official, Community, and Featured are ownership/editorial labels rather than permission boundaries; every mod runs with the Letta Code process's permissions.
- Current Letta Code has per-agent, client-local MCP management through `/mcp`, including local stdio and remote HTTP/SSE transports. Authentication may use explicit headers, process-environment tokens, or supported browser OAuth; these client credentials are distinct from agent-scoped secrets. Newer API-backed clients may also expose server-registered MCP tools as a separate global surface. Verify installed version and backend before exact setup instructions.
- Skills remain preferable when a capability can be expressed as editable procedural knowledge or a thin CLI/API wrapper; MCP is appropriate for an existing MCP service/tool surface.

## Models / providers

- OpenAI-compatible BYOK/provider setup is available in the current web UI: `chat.letta.com` → bottom-left account menu → Models → Add LLM key → OpenAI-Compatible. It uses an OpenAI-compatible Chat Completions endpoint and discovers models from `/models`; warn users to connect only trusted endpoints because prompts/messages/tool schemas/tool results are sent there.
- Letta Code CLI `0.28.0+` publicly added OpenAI-compatible provider connection support to the connect-provider flow, including base URL handling. Verify installed version and current `letta connect --help` before giving exact flags.
- Local/custom provider mods are Local-mode/local-agent only; they do not register providers for cloud-hosted agents.
- For OpenAI-compatible local/agent-as-model bridges, lead with a trusted mod rather than an external proxy when the installed mod surface supports it.
- Letta Code also offers an opt-in Local App Server OpenAI-compatible bridge for compatibility clients. Treat it as a bridge rather than full Agent SDK equivalence: it requires App Server authentication off loopback, has no interactive approver, and does not expose the full native run/tool/conversation-control surface.

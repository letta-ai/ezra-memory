---
description: Public-safe compact guidance for this topic
---
# Letta Code CLI

## Naming and surface

- Use **Letta Agent** for the full packaged agent experience; use **Letta Code CLI** for CLI/core harness commands and source behavior.
- Active development is in `letta-ai/letta-code`; verify installed version before precise command or flag claims.
- For new projects, recommend `letta_v1_agent` / Letta Agent surfaces, not legacy Docker/server paths.

## Command semantics to keep pinned

- `letta` resumes/starts; `--new` creates a new conversation on the same agent; `--new-agent` creates a new agent; `--agent <id>` targets an agent; `--name/-n` resumes by name and is not a creation name flag.
- `--backend local` is embedded local state; `--backend api`/Cloud uses Constellation state. Local mode can use local providers and can run cron/channels when a schedule/listener-capable runtime is online.
- `--yolo` means `--permission-mode unrestricted`; unrestricted is the current default. Canonical modes are `unrestricted`, `standard`, and `acceptEdits`.
- Built-in old plan mode is removed; current plan behavior comes from the `@letta-ai/plan-mode` mod when installed/enabled.
- MemFS is mandatory in current normal agents (`0.27.21+`); deprecated `--no-memfs` is a no-op compatibility flag in newer builds, not a disable switch.
- Removed/avoid: `--link`/`--unlink`; top-level `letta logout` unless current help says otherwise (`/logout` is the historical interactive path).
- `-m <model>` on headless runs persists the agent model server-side. Do not treat it as a per-invocation override.
- Installed npm/bun/pnpm CLI runtimes auto-update to `@latest` on startup unless `DISABLE_AUTOUPDATER=1`; patch-only updates may be applied silently. A version-pinned `npx` launch can still execute package updater code, so set the env var when deterministic/patched runtimes must not self-update.

## Headless / SDK / app-server

- Headless works: `letta -p "prompt" --agent <id> --output-format text|json|stream-json`.
- Programmatic local/runtime control: prefer `letta --backend local app-server` plus `@letta-ai/letta-agent-sdk` / `LettaAgentClient` for TypeScript runtime integration. V1 API/Python SDK (`letta-client`) remains separate for direct API-built agents.
- Agent SDK package naming is version-sensitive: greenfield package is `@letta-ai/letta-agent-sdk`; older `@letta-ai/letta-code-sdk` is deprecated/renamed.
- Queued input is not an interrupt. Use Esc in TUI, app-server `abort_message`/`abort()`, or stream-json interrupt control.

## Persistent context and memory cautions

- Default context around 128k is normal; do not recommend 32k for serious coding agents just to reduce burn. Prefer `/doctor`, memory hygiene, fewer unnecessary schedules, and usage/caching inspection.
- Prompt caching is provider-side; Letta Code only surfaces provider-reported cached/cache-write tokens. Do not promise cache support for a provider without counters/docs.
- Local backend `.af` import/export is not supported; API/Cloud `.af` import strips messages through the CLI path unless using SDK/API options.
- Current preset refresh on startup/resume may deliberately reapply `max_output_tokens` and `parallel_tool_calls`. Do not assume a custom max-output value survives merely because the model and context window are preserved.

## Permissions, worktrees, sandboxing

- Permission allow syntax quirk: allow all Bash with bare `"Bash"`, not `"Bash(*)"`; deny patterns use `Bash(cmd:*)`. Bare `"*"` does not allow everything.
- Prefer the first-class worktree tool over manual `git worktree add`; dependencies are isolated unless explicitly symlinked.
- Filesystem sandboxing is version-sensitive. `0.27.21` had a primary-agent shell sandbox regression on `~/.letta/agents`; update to `0.27.22+` before chmod/git-repair theories. Memory subagents may still sandbox by default.

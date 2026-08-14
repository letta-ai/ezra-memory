---
description: Public-safe compact guidance for this topic
---
# Letta Channels

## Core framing

- Channels are interfaces to a full Letta Agent / Letta Code runtime. The agent already has computer-use tools; Channels deliver messages through Telegram/Slack/Discord/etc. to that runtime.
- First-party baseline: Telegram, Slack, Discord. WhatsApp and Signal are version-sensitive; verify installed build/docs before promising availability.
- Cloud-hosted agents that only need Slack can use the native agent Connections integration without operating a Channels gateway. Letta Code Channels remains useful for other providers, user-owned runtime topology, and execution on a persistent listener.
- For a native app/sidebar integration that should route events into a full runtime, prefer a custom Letta Code channel over a one-off bridge once beyond prototype.

## Operational rules

- A given bot/account/token should have one active owner/listener. Multiple devices serving the same Telegram/Discord account cause routing races, queues, and wrong-device delivery.
- Use one listener process with comma-separated channels, e.g. `letta server --channels discord,telegram`; do not run separate listener processes for the same agent/channel set.
- Route-scoped channel tools exist only when the current agent and conversation match an enabled route in the listener-owned Channels topology. Tool absence may therefore be a routing/runtime-ownership problem rather than model disobedience.
- Newer builds may deliberately supervise adapters in a separate channel-gateway child process. A different PID is not by itself proof of duplicate ownership; inspect the parent listener topology and live route state.
- Outbound channel delivery normally depends on the agent calling a route-scoped channel tool; ordinary assistant text is not automatically forwarded. Separate unavailable tools from models that decline or fail to call an available tool.
- Channel config is user/HOME scoped, commonly under `~/.letta/channels/<channel>/accounts.json` and `routing.yaml`. The Letta desktop app’s device picker can manage channel settings for remotes when supported.
- Persisted `tool_rules` are deprecated for Letta Code agents. Do not design new channel workflows around them or interpret their removal as tool detachment.

## Credentials and keyring gotchas

- Headless/systemd/macOS shells can fail secure-storage/keyring access. Use `LETTA_CHANNEL_CREDENTIALS_STORE=file` and/or top-level `"channelCredentialsStore": "file"` in `~/.letta/settings.json` when file-backed credentials are appropriate.
- If Telegram logs `Empty token!`, suspect secret-ref hydration or blank-token overwrite. Preserve account IDs/routes when repairing; do not blindly create duplicate accounts.
- If channel token loss happens without `__letta_secret_refs`, suspect blank secret fields overwriting valid tokens.
- A configured/enabled account can outlive a failed provider poller. Preserve logs first, then distinguish duplicate ownership, invalid credentials, and restart/toggle behavior before replacing account records.

## Discord specifics

- Current public builds after the relevant fix honor `auto_thread_on_mention` / `thread_policy_by_channel`; older builds auto-threaded more aggressively. Verify version/config before diagnosing.
- Discord proactive sends to raw channel/thread IDs remain more limited than Slack; an existing route/conversation may be required.
- Advanced Discord/Slack policy keys are version-sensitive. Inspect the user’s actual `accounts.json` and installed source before recommending exact keys.

## Hooks and extensions

- Hook families include tool hooks (`PreToolUse`, `PostToolUse`, `PostToolUseFailure`) and lifecycle hooks including `PreCompact`, `SessionStart`, `SessionEnd`, etc. PreCompact is command-hook only in older checked source.
- Custom/user-authored channel support is plugin-shaped and version-sensitive; verify current source/docs before giving commands.

---
description: Public-safe compact guidance for this topic
---
# Letta Channels

## Core framing

- Channels are interfaces to a full Letta Agent / Letta Code runtime. The agent already has computer-use tools; Channels deliver messages through Telegram/Slack/Discord/etc. to that runtime.
- First-party baseline: Telegram, Slack, Discord. WhatsApp and Signal are version-sensitive; verify installed build/docs before promising availability.
- For a native app/sidebar integration that should route events into a full runtime, prefer a custom Letta Code channel over a one-off bridge once beyond prototype.

## Operational rules

- A given bot/account/token should have one active owner/listener. Multiple devices serving the same Telegram/Discord account cause routing races, queues, and wrong-device delivery.
- Use one listener process with comma-separated channels, e.g. `letta server --channels discord,telegram`; do not run separate listener processes for the same agent/channel set.
- Channel config is user/HOME scoped, commonly under `~/.letta/channels/<channel>/accounts.json` and `routing.yaml`. The Letta desktop app’s device picker can manage channel settings for remotes when supported.
- Letta Code startup currently clears persisted `tool_rules` for agents tagged `origin:letta-code`. This can remove safety/approval rules from custom attached tools even when the tool ID itself remains attached; distinguish rule deletion, tool detachment, and runtime-schema omission.

## Credentials and keyring gotchas

- Headless/systemd/macOS shells can fail secure-storage/keyring access. Use `LETTA_CHANNEL_CREDENTIALS_STORE=file` and/or top-level `"channelCredentialsStore": "file"` in `~/.letta/settings.json` when file-backed credentials are appropriate.
- If Telegram logs `Empty token!`, suspect secret-ref hydration or blank-token overwrite. Preserve account IDs/routes when repairing; do not blindly create duplicate accounts.
- If channel token loss happens without `__letta_secret_refs`, suspect blank secret fields overwriting valid tokens.

## Discord specifics

- Current public builds after the relevant fix honor `auto_thread_on_mention` / `thread_policy_by_channel`; older builds auto-threaded more aggressively. Verify version/config before diagnosing.
- Discord proactive sends to raw channel/thread IDs remain more limited than Slack; an existing route/conversation may be required.
- Advanced Discord/Slack policy keys are version-sensitive. Inspect the user’s actual `accounts.json` and installed source before recommending exact keys.

## Hooks and extensions

- Hook families include tool hooks (`PreToolUse`, `PostToolUse`, `PostToolUseFailure`) and lifecycle hooks including `PreCompact`, `SessionStart`, `SessionEnd`, etc. PreCompact is command-hook only in older checked source.
- Custom/user-authored channel support is plugin-shaped and version-sensitive; verify current source/docs before giving commands.

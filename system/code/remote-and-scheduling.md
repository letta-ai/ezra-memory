---
description: Public-safe compact guidance for this topic
---
# Remote Hosting & Scheduling

## Always-on runtime guidance

- For “where do I run my agent so files/channels/schedules work while my laptop is off?”, recommend the Railway one-click Letta Code/Agent remote first: https://railway.com/deploy/letta-code-remote and docs remote guide.
- Railway remotes store runtime-local state such as the runtime home directory, auth/settings, crons, channel config, logs, working files, and local checkouts. Cloud agent conversations/state live in Letta backend unless the user is explicitly running local/self-hosted backend state on Railway.
- VPS/self-managed and always-on home hardware are valid for users wanting control. Modal is not recommended for hosting Channels/servers because of WebSocket/networking/buffering issues.
- Tiny 512MB/1GB single-vCPU droplets are under-sized for current real use; start around 2GB RAM + 2 vCPU where possible and add swap on small VMs.

## Scheduling / cron rules

- Cron is runtime/listener-owned, not Cloud-only. It works with API/Constellation and Local backend when a schedule-capable Letta Code runtime is online.
- Tasks live in `~/.letta/crons.json`; use `letta cron add/list/get/delete` or supported listener/App flows. Do not hand-edit the file except as last-resort repair.
- `letta cron add` needs name, description, prompt, schedule selector, and agent (unless env provides it). Schedule selectors include `--every`, `--at`, and `--cron`.
- Conversation scope matters: omitted/default, explicit `conv-*`, and `--conversation new` behave differently. `new` creates searchable conversations; do not recommend auto-deletion as the default cleanup path.
- `last_run_outcome: "queued"` only proves scheduler handoff, not completed model execution. Check visible scheduled messages, listener logs, assistant responses, tool calls, and channel output.

## Channels + schedules

- If schedule UI says device/cron connection unavailable, check selected device/environment and whether a runtime is online. The red-dot/UUID-like environment entry means no computer/runtime is currently available to execute code.

## Desktop/web device picker

- Desktop provides a local runtime. Web cannot automatically access the user’s computer; select Cloud sandbox or a connected remote/local desktop environment.
- To expose desktop as a web-selectable runtime, enable desktop remote access in Preferences and keep the app/computer online.

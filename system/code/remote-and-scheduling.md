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

- Scheduling ownership depends on the runner. Local-runner tasks require an online schedule-capable runtime; durable Cloud-runner tasks use Cloud scheduling. Inspect installed help before relying on runner-selection flags.
- Local-runner tasks live in the runtime's local cron store; Cloud-runner tasks use Cloud schedule endpoints. Use `letta cron add/list/get/delete` or supported listener/App flows. Do not hand-edit local state except as last-resort repair.
- `letta cron add` needs name, description, prompt, schedule selector, and agent (unless env provides it). Schedule selectors include `--every`, `--at`, and `--cron`.
- Conversation scope is version-sensitive. In current releases, omitted `--conversation` means `new`; `self` captures the active conversation, `default` remains explicit, and a concrete conversation ID pins that thread. Existing schedules are not rewritten by an upgrade.
- Recurring Cloud cron expressions use UTC, while raw local-runner cron uses the computer timezone. One-time `--at` values are parsed by the creating process and stored as an absolute time.
- Fresh schedule-created conversations remain searchable; do not recommend auto-deletion as the default cleanup path.
- `last_run_outcome: "queued"` only proves scheduler handoff, not completed model execution. Check visible scheduled messages, listener logs, assistant responses, tool calls, and channel output.
- Keep recurring schedules as stable triggers that tell the agent to read the current procedure/state from a canonical skill or memory file. Do not embed mutable appointments or task state directly into the schedule prompt.

## Channels + schedules

- Scheduled channel sends require the scheduled conversation to match the channel route and execute within the same listener-owned topology. If the channel tool is absent, compare route conversation, scheduler owner, and runtime ownership before blaming the model.
- If schedule UI says device/cron connection unavailable, check selected device/environment and whether a runtime is online. The red-dot/UUID-like environment entry means no computer/runtime is currently available to execute code.

## Desktop/web device picker

- Desktop provides a local runtime. Web cannot automatically access the user’s computer; select Cloud sandbox or a connected remote/local desktop environment.
- To expose desktop as a web-selectable runtime, enable desktop remote access in Preferences and keep the app/computer online.

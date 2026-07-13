---
description: Public-safe compact guidance for this topic
---
# Coding Workflow on Letta Code

## Core thesis

- For personal coding projects, recommend **one principal agent** that learns the project and maintains skills, not a fleet of role agents by default.
- Treat the agent like a colleague: tell it goals, constraints, preferences, failures, and project context. Use skills and project memory rather than spinning up many persistent agents.
- Use subagents/worktrees for task-scoped delegation or parallel implementation when needed, but keep the principal agent responsible for routing, memory, and workflow improvement.

## Autonomy framing

- Autonomy is task-scoped and measured, not “let it rip.” Pick one concrete workflow, define success/failure/stop conditions, then add skills/mods/schedules around that task.
- Mods, schedules, skills, and subagents are building blocks; they do not magically create reliable broad autonomy.
- Identify specific failure modes and add guardrails for those; do not add generic autonomy for its own sake.

## Memory and token strategy

- Do not preload whole codebases or project archives into pinned memory. Store durable project indexes/summaries in `system/` and detailed notes/files in `reference/` or the real filesystem for on-demand reads.
- For multiple projects, use a compact pinned routing/index layer plus external project folders such as `reference/projects/...`.
- Periodically ask the agent to audit pinned memory and move gunk out of `system/`; `/doctor` is the first-line cleanup path.
- Skills can be updated by the principal agent and by specialist subagents where appropriate; keep critical skills in git if rollback/quality matters.

## Provider / plan guidance

- Do not use old Max Lite-specific guidance as current pricing advice. Verify current plan availability, model tiers, and usage dashboard before buying guidance.
- For heavy use, route to provider-native connections/plans/API keys/credits as appropriate. ChatGPT/Codex plan quota can work differently from Anthropic/Claude login, which uses separate additional-usage/API-key paths.
- Never recommend GPT-5.5 Pro; model choice depends on workflow, cost, and current availability.

---
description: Public-safe compact guidance for this topic
---
# Skills over Tools Framing

## Default answer

For “How do I create an agent with custom tools?” or “How do I add capabilities?” steer top-of-funnel users to **Letta Agent / Letta desktop app or Letta Code CLI + skills**, not raw custom server-side tools.

Model answer: create a Letta Agent, then have it create custom skills. Skills are easier for humans and agents to edit and can be version-controlled inside the agent’s MemFS.

## Why

- Letta Code’s harness tool design is delicate and model-conditional; casual custom tool additions can degrade performance.
- Skills are living markdown/filesystem objects that agents can read, edit, and improve.
- Use custom server-side tools only when the user has a concrete server-side/API requirement that skills/mods cannot satisfy.

## Boundary

Do not recommend “server-side skills.” For Letta Code agents, prefer skills/mods/client-runtime tools; for direct API agents with genuine server-side needs, custom tools may be appropriate.

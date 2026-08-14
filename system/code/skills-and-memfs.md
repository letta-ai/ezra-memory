---
description: Public-safe compact guidance for this topic
---
# Skills & MemFS

## Skills

- Skills are `SKILL.md` directories with frontmatter; current tracked skills should include non-empty `name` and `description`.
- Skill source priority is generally project (`.agents/skills`, with legacy `.skills` fallback), agent/MemFS skills, global `~/.letta/skills`, then bundled skills. Verify installed version and failing surface.
- Skill creation exists through `/skill` / skill-creator mode plus bundled `creating-skills` and `acquiring-skills`. Reflection does not automatically create skills.
- No documented REST/SDK `uploadSkill` endpoint for an existing Cloud agent’s MemFS. Use `letta skills install ... --agent <id>` or push skill files to the MemFS git repo.

## MemFS rules

- `system/` pinning is recursive. Anything volatile/dynamic should live outside `system/` and be read on demand.
- Files are the representation of agent memory/context, not just storage; editing `system/` edits pinned prompt after sync/recompile.
- Use compact pinned indexes and concrete double-bracket links such as `[[reference/architecture/conversations-and-memory.md]]` for progressive disclosure.
- A double-bracket path is a discovery link, not an automatic include or semantic retrieval instruction. External file bodies enter context only after an explicit filesystem read. Current docs say external paths/descriptions are visible, but current public git-MemFS renderers may show only generic external paths while skill descriptions remain visible; do not depend on an external file description as the sole retrieval trigger.
- `/doctor` is the first-line memory/context cleanup path. Context and memory are the same conceptual problem in Letta; distinguish pinned memory, on-demand MemFS, tool definitions, and conversation history only when debugging token pressure.
- Letta Code `0.28.4+` disables inherited GPG signing for harness-managed MemFS Git operations. For `gpg: signing failed: No secret key` during memory initialization/writes/rebase/reflection on older builds, update before changing global Git config or assuming a real merge conflict.

## Import/migration notes

- Official ChatGPT memory-import skill exists for ChatGPT exports; Claude exports need adapter/format verification.
- For dynamic project/state data, tell the agent where to read files rather than copying live data into `system/`.

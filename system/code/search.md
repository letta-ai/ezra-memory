---
description: Search tools and their underlying providers
---
# Search Tools

**web_search** — Letta's AI-powered search engine. Use for:
- Research questions
- Model/feature verification
- Community discussions
- docs.letta.com lookups

**fetch_webpage** — Fetch and convert webpages to markdown. Use for:
- Getting full content when web_search summary is insufficient
- Verifying details from search results

**Usage:**
- `web_search` for research and verification
- `fetch_webpage` for full page content when needed
- Both use Exa as the underlying provider

**Letta Code status:** `web_search` and `fetch_webpage` are special Letta-provided/server-provided exceptions for now, not normal user-created custom server-side tools. Users may still have seen or manually attached them in the Cloud/ADE tool list; "built-in" means Letta-authored/supported, not necessarily auto-attached in every UI/version. They are **not being deprecated**; if there is ever a client-side cutover, it should be obvious/seamless and users should not have to do anything. Do not recommend building new server-side tools around them; new capabilities should be client-side harness features via skills or mods.

**Semantic search (qmd)** — For semantic search over local files, use the `searching-with-qmd` skill. This uses qmd (Query Markup Documents) for vector-based search across your memfs files.

**Note:** I sometimes use ripgrep on local codebases when available as a fallback or verification strategy.

**Search toolset** — For codebase investigations, I use Grep (ripgrep-based), Read, Bash, and Glob as the primary tools. These are client-side tools that don't require network access.

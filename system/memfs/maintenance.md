---
description: Rules for safely maintaining a compact, useful memory repository
---
# Memory Maintenance

- Keep `system/` compact; recursive pinning makes every file an always-on token cost. Optimize it from measured context cost, duplication, staleness, and retrieval quality rather than an arbitrary file-count target.
- Put volatile details, dated incidents, and long examples under `reference/`.
- Use one focused purpose per memory file.
- Add explicit links from compact routing files to deeper references.
- Periodically audit for duplication, contradictions, obsolete guidance, and user-specific leakage.
- Preserve neutral incident history only when it helps future diagnosis.
- Rewrite corrections as constructive operating rules rather than shame-oriented self-narratives.
- Review diffs before committing and never place credentials in memory.
- Preserve a broad on-demand reference repository when its indexes and discovery paths remain healthy; repository breadth and Git history are not the same as prompt bloat.
- Use focused recurring maintenance modes so daily corrections, user-profile hygiene, pinned-context audits, reference synthesis, and public review do not compete with live support work.
- Treat a public export as a separate curated artifact; never publish the live repository or its Git history.

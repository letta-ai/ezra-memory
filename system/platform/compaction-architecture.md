---
description: Public-safe compact guidance for this topic
---
# Compaction Architecture

## Load-bearing facts

- Compaction is server-side/tool-less. The compaction LLM sees the compaction prompt and the messages being summarized; it cannot use client tools, skills, or MemFS reads at runtime.
- `compaction_settings.prompt` is the instruction surface. Do not tell users to “point compaction at a skill file.”
- Letta Code has a PreCompact hook around client/listener compaction flow, but that does not give the compaction LLM tools or skills.
- Sliding-window compaction starts from a message fraction but is token-budget shaped; it can summarize more than the nominal fraction if retained messages are too large.
- Compaction message counts are internal transcript entries, not just visible chat bubbles; tool activity can crowd out human-visible turns.

## Practical support

- Keep compaction prompts concise. If summaries are too verbose, use `compaction_settings.clip_chars` as a character cap.
- Repeated summary/system-alert residue can pollute recent context; prefer supported clear/summarize paths over raw DB deletes.
- Do not proactively tune `sliding_window_percentage` and context window together for average users; summarization behavior is fickle.
- If someone wants a tool call tied to compaction for a higher-level goal such as retitling conversations or producing formatted quantitative reports during summarization, first ask what they are trying to accomplish. Overriding compaction is probably not the best primitive: compaction happens only at compaction events, so any derived title/action may be quite stale and the compaction summarizer is tool-less. For quantitative or reporting goals, use the agent rather than compaction. Look for a better agent/lifecycle/workflow primitive before proposing compaction changes.
- If compaction churn occurs, check token-estimate bugs, excessive tool output, huge pinned context, and archival tag metadata bloat.

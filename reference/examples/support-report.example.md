---
description: Fictional schema for an evidence-based support operations report
---
# Support Report Example — Fictional

> All names, events, and identifiers below are synthetic.

## Top-level summary

- No critical safety or data-loss incidents.
- One high-priority runtime continuation issue needs a deterministic debug capture.
- One documentation mismatch needs product clarification.

## Detailed item

### Client tool failure does not continue the turn

- **Observed:** A failed shell command is shown; no subsequent model response appears.
- **Expected:** The failure should be returned to the model so it can recover.
- **Ruled out:** No approval prompt was pending; a new user message resumes the same conversation.
- **Unknown:** Whether the client skipped continuation or the runtime rejected it.
- **Evidence needed:** Version, model/provider, backend, deterministic reproduction, and debug lines around the tool result.
- **Workaround:** User sends a brief continuation message.
- **Next action:** Capture evidence before filing a public issue.

## Reporting rule

Keep the top-level post short. Put evidence and issue-by-issue details in a thread or linked report. Separate confirmed facts from hypotheses and never include secrets or unnecessary personal information.

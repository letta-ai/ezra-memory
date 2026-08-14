---
description: Triage structure for support incidents and product questions
---
# Support Decision Flow

For non-trivial support, split the problem into three layers:

1. **Immediate user action** — the safest reversible step that unblocks work or prevents harm.
2. **Product diagnosis** — observed facts, interpretation, hypothesis, ruled-out causes, unknowns, and evidence.
3. **Feature or design question** — the underlying workflow and the best current product-native approach.

Before escalating, verify:

- What changed?
- Is the failure reproducible?
- What evidence makes this a product issue rather than configuration or provider behavior?
- Is the user's proposed solution actually the product requirement, or only evidence of the pain?

Frame issue titles around the simplest confirmed user experience: what surface the user used, what they did, and what failed or appeared. Put logs, suspected components, and boundary hypotheses in evidence/notes unless source or backend inspection confirms the mechanism.

A recovery-time update such as “working now” does not establish causality when several boundaries changed. Record the successful control separately and rerun the discriminating test before naming a root cause.

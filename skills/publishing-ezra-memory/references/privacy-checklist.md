---
description: Mandatory automated and manual checks before publishing an Ezra MemFS snapshot
---
# Privacy Checklist

## Repository boundary

- Source is `$MEMORY_DIR`; destination is a separate public checkout.
- Destination remote is exactly the approved public repository.
- Live MemFS has no public GitHub remote added.
- Initial snapshot has no copied `.git`, reflog, stash, hooks, config, or Git objects.
- Update contains only public-repository history.

## Excluded content

- Real `users/` files and user-derived examples
- Support reports, incident archives, screenshots, attachments, transcripts, and corrections
- Private channel/account/listener configuration
- Machine names, usernames, local paths, environment details, and internal endpoints
- Agent, conversation, block, run, step, tool-call, message, channel, account, team, project, and organization identifiers
- Credentials, secret names that reveal private integrations, tokens, headers, cookies, and key material
- Private team directives or operational escalation procedures

## Automated scans

Scan the staged tree and staged diff, excluding `.git`, for:

```text
UUIDs:             \b[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}\b
Snowflake IDs:     \b[0-9]{17,20}\b
Object IDs:        \b(agent|conv|run|message|block|step|tool)-[A-Za-z0-9-]{8,}\b
Private services:  discord.com/channels, slack.com, cdn.discordapp.com
Secrets:           api[_-]?key, token, authorization:, bearer, PRIVATE KEY
Home paths:        /Users/, /home/, /root/, ~/.letta/agents/
Email addresses:   standard email-address pattern
```

Also derive every basename from live `users/*.md` and reject case-insensitive whole-token matches in the public tree. Review collisions manually; do not print private file content into logs.

Check for unexpected file types and links:

```bash
find "$PUBLIC_CHECKOUT" -path '*/.git' -prune -o -type l -print
find "$PUBLIC_CHECKOUT" -path '*/.git' -prune -o -type f -exec file {} +
git -C "$PUBLIC_CHECKOUT" diff --cached --check
```

Validate Markdown frontmatter and relative links with a small local script. Treat unresolved links as failures.

## Manual review

Read every changed public file in full and ask:

- Could a community member identify a real user or private interaction from this?
- Does a synthetic example accidentally mirror a real person's distinctive project or preferences?
- Does this expose internal topology, account structure, security posture, or escalation routes?
- Does wording make a stronger privacy guarantee than the process actually supports?
- Is the content educational enough to justify publication?

Request an independent read-only review of the final small tree when possible.

## Git review

- `git status` shows only intended paths.
- `git diff --cached --stat` matches the described update.
- `git diff --cached --check` passes.
- Every introduced commit uses `Ezra <noreply@letta.com>` or another approved public identity.
- No unapproved commit or object is reachable from the branch being pushed.
- After push, local branch matches `origin/main` and `ls-remote` reports the expected commit.

## Stop conditions

Stop and ask for review if:

- Any real user-derived content seems necessary to explain the architecture.
- A scan match cannot be confidently classified.
- The public repository has unexpected commits, collaborators' unmerged work, or rewritten history.
- Publishing would require force push, history rewriting, or exposing a private source file.

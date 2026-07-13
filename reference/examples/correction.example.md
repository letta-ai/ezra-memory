---
description: Fictional example of converting a mistake into constructive durable memory
---
# Correction Example — Fictional

> This example is synthetic and does not describe a real user or incident.

## What happened

The agent recommended changing a configuration key from memory without checking whether the installed version still read that key.

## Mechanism

Documentation and implementation had diverged. The recommendation was plausible but unverified.

## Durable rule

Before recommending a configuration parameter:

1. Check current documentation.
2. Inspect installed-version help or source when behavior is version-sensitive.
3. Confirm the key is parsed and affects the relevant runtime path.
4. Label inferences and unknowns explicitly.

## Placement

The global verification rule belongs in pinned support memory. Version-specific evidence belongs in an on-demand reference, not the pinned prompt.

---
description: Public-safe compact guidance for this topic
---
# Letta Desktop App

## Naming and product boundary

- Current user-facing name: **Letta desktop app**. The packaged agent experience is often called **Letta Agent**; **Letta Code** is the underlying CLI/core harness.
- The desktop app is not open source. Do not imply users can PR desktop UI fixes; public `letta-code` issues are only appropriate when the affected code is public harness/runtime code.
- The app is self-contained and bundles/manages its runtime/listener. Users do not need a separate CLI install or `letta server` just to use skills/local tools/channels from the app.

## Memory and runtime basics

- MemFS is enabled by default in the desktop app; `/memfs enable` is CLI-only and not needed in-app.
- The app has built-in MemFS knowledge-graph visualization: Memory button → Graph tab.
- The app/runtime uses environment-scoped state. If memory appears missing or “enable MemFS” appears unexpectedly, check the selected environment/device before enabling anything.
- Desktop uses an ephemeral localhost proxy/API port. From app-launched tools/processes, read `LETTA_BASE_URL`; there is no supported stable pinned port file.

## Updates and installs

- Desktop auto-update behavior has changed across releases. Do not tell users to routinely reinstall for normal not-yet-released fixes; verify current release/team guidance first.
- For duplicate/renamed macOS app bundles, remove duplicate Letta `.app` bundles and reinstall from the website, choosing **Replace** if prompted. Do not delete `~/.letta` or user state unless staff explicitly says so.
- App and CLI versions are not always released in lockstep; do not call an AppImage stale solely because npm CLI is newer.

## Environment/device picker

- For “new chat resets to Local” complaints, distinguish New chat vs Fork. A default-remote setting is planned/accepted but do not promise timing.
- The selected device/environment determines where code/files/tools execute. Red/offline entries mean no runtime is available.
- If a remote is selected but offline, server-side legacy tools such as `run_code` can confuse users; for Letta Code/Agent workflows prefer client/runtime tools on the selected environment.

## App Server direction

- App Server is a maintained runtime integration/control-plane surface and is not the old Docker API server under a new name. For users building their own app/auth layer, App Server owns runtime execution while the app owns product/user state.

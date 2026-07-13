---
description: Explains why live per-user memory is excluded from the public snapshot
---
# Private user memory is not published

No live user record is included in this repository. The `users/` directory exists only to make that privacy boundary explicit.

See the entirely fictional schema at [user-profile.example.md](../reference/examples/user-profile.example.md).

User-specific memory belongs outside the recursively pinned `system/` tree and must never be disclosed to another user.

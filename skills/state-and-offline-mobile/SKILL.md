---
name: state-and-offline-mobile
description: Offline cache, network recovery, and sync queues for Ionic apps. Use when the app must work with poor connectivity or local SQLite.
---

# Offline and Sync

Confirm the local store already used by the app, such as SQLite, Network, or Preferences, before adding another.

1. Show offline state. Queue writes only if the product already supports offline work.
2. Make sync idempotent. Resolve conflicts explicitly.
3. Do not cache secrets in plain Preferences.
4. Refresh stale lists when the network returns.

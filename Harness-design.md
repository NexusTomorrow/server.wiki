![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781)

The design for what's still to build in the test harness: replaying a failure from its seed, and settings overrides through the settings registry. Step 3's stages built the harness, its stepped maps and its pregame and world scenarios, the replication flush's allocation check among them, described on [Harness](Harness) and its references; this page holds the rest. Which tests run where, and what never leaves your machine, stay on [Server core design](Server-core-design#verification), and [Roadmap](Roadmap) says how far the build has got.

## The idea

### In short

A failed scenario can be replayed exactly from the seed it ran with, because the harness logs it. A scenario overrides settings through the same registry the console uses.

### Why

A failure that depends on randomness is only worth having if it can be run again.

## Decisions

### Locked

**Seeded randomness is logged per test,** so a failure replays from the seed it ran with.

**Setting overrides go through the settings registry,** per test, once the registry exists.

### Open

- Nothing in the design.

### Rejected

None recorded yet.

## Verification status

| Claim | Basis |
|---|---|
| **That a scenario's expectations match the client** | Written from the facts on [Client protocol](Client-protocol); a real client in the world is the cross-check |

## Open questions

- The load test that puts hundreds of headless clients in one map is on [Server core design](Server-core-design#hosting).

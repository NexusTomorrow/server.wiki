![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781)

The design for what's still to build in the test harness: stepped maps, a headless client in the world, the allocation gate and the world scenarios. Step 3's first stage built the harness and its pregame scenarios, described on [Harness](Harness) and its references; this page holds the rest. Which tests run where, and what never leaves your machine, stay on [Server core design](Server-core-design#verification), and [Roadmap](Roadmap) says how far the build has got.

## The idea

### In short

A scenario's maps run on a stepped scheduler, so a test moves the world forward a tick at a time and nothing runs between its steps. A headless client enters the world in the client's order and moves in it. Any steady-state allocation in a map's tick fails the test outright.

### Why

A map ticks on its own, on threads the test doesn't own, so a test that asserts on the world needs to say when the world moves. And an allocation in a steady tick is a cost every map pays every tick, so the cheapest place to catch it is the test that makes it.

## Decisions

### Locked

| Harness control | Does |
|---|---|
| **Stepped maps** | A scenario's maps run on a stepped scheduler in 25 ms steps of test time: pause, step n ticks, or step until a condition or a cap. Each step ticks the maps that are due in the order they registered, with no stagger, so a paused scenario is deterministic |
| **Scripted world entry** | Select a character, read the entry messages in the client's order, take control, report the zone and wait for the end of the loading screen, in one call; then move with one message at a time |
| **Seeded randomness** | Logged per test, so a failure replays |
| **Setting overrides** | Per test, through the settings registry |

**The allocation gate fails a test outright:** any steady-state allocation per map tick or per flush.

### The world scenarios

The world scenarios cover a character alone in the world:

- a created character enters the world in the client's order;
- the zone the client reports is saved when it leaves, and it re-enters where it stood;
- a second login enters once the first session's character is handed back;
- a character whose world is held can't enter;
- a world message under another tag ends the session;
- stopping the server saves where every character stood;
- a logged-out character can be selected again;
- a steady-state map tick, and one that applies the client's movement, allocate nothing.

The fixtures are our own: an open world 1, a held world 2, and a start location in each.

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

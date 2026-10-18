![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781)

The design for the test harness: the real server run in-process with headless clients that speak the client's protocol, and the scenarios that drive it. Step 3's first stage builds it with the pregame scenarios; its second stage adds stepped maps, a headless client in the world and the world scenarios. Which tests run where, and what never leaves your machine, stay on [Server core design](Server-core-design#verification). [Roadmap](Roadmap) says how far the build has got.

> [!NOTE]
> **Step 3's first stage of this design is built.** [Harness](Harness) describes what's built; this page stays the direction for the rest.

## The idea

### In short

A scenario starts the real host in-process, on free loopback ports, with a fresh database and a fake clock, and connects headless clients to it over real sockets. It sets things up through the command layer and asserts on what the clients receive, with expectations written from what the client needs.

### Why

The checks that matter are the ones a real client would notice, and a scenario is the closest a test gets to one without the client: the same host, the same sockets and the same bytes. Driving it through the command layer means a scenario changes the server the way an admin would, never by reaching into an owner.

## Decisions

### Locked

**The test harness runs the server in-process with headless clients** speaking the real protocol. Scenarios drive the server through the command layer and assert on what the clients receive, with expectations written from what the client needs.

**It runs the real host.** The harness builds the same composition as the server ([Host design](Host-design)), on free loopback ports, with a fresh database and fixture tables. Fixtures use made-up values, never rows from the client's tables.

**A headless client's side of each message comes from the same declaration** as the server's, so the two can't drift apart.

| Harness control | Does |
|---|---|
| **Virtual clock** | Owners tick on test time |
| **Stepped maps** | A scenario's maps run on a stepped scheduler in 25 ms steps of test time: pause, step n ticks, or step until a condition or a cap. Each step ticks the maps that are due in the order they registered, with no stagger, so a paused scenario is deterministic |
| **Seeded randomness** | Logged per test, so a failure replays |
| **Scripted login** | From the first handshake to character select in one call |
| **Scripted world entry** | Select a character, read the entry messages in the client's order, take control, report the zone and wait for the end of the loading screen, in one call; then move with one message at a time |
| **Setting overrides** | Per test, through the settings registry |

**Two gates fail a test outright:** any steady-state allocation per map tick or per flush, and an owner that stops ticking.

### The first scenarios

The pregame scenarios cover what a real client would trip over first:

- a game token works once, and an expired one is refused;
- a second login replaces the first;
- two accounts can't share a character name in any case;
- a message below `Fields` is dropped, and the session carries on.

The world scenarios, with the second stage, cover a character alone in the world:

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
| **That a scenario's expectations match the client** | Written from the facts on [Client protocol](Client-protocol); a real login against the first stage is the cross-check |

## Open questions

- The load test that puts hundreds of headless clients in one map is on [Server core design](Server-core-design#hosting).

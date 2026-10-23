![design, superseded](https://img.shields.io/badge/design-superseded-6e7781) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781)

The design the host was built to: the one process that builds the server from its configuration, checks that configuration and the database before it listens, and starts and stops everything in order, the maps included. Everything on it is built, and it's described on [Host](Host) and [Host lifecycle](Host-lifecycle).

> [!NOTE]
> **Read [Host](Host) for what's built.** Its one open question, whether shutdown's wait for the saves should be bounded, is on [Host lifecycle](Host-lifecycle#known-edges).

## The idea

### In short

The server is one process with one composition root, shared with the harness. It won't start on a setting it can't use or a database that isn't migrated, and it stops in the reverse of the order it started, so every save that was queued commits.

### Why

The [harness](Harness) builds this same host in-process, so the composition the tests drive is the one that runs. A setting checked at start turns a mistake into a refusal to start, not a failure at the first login. And the shutdown order is what keeps saves whole.

## Decisions

Every decision here is built and moved to [Host](Host) and [Host lifecycle](Host-lifecycle): the shared composition root, the settings checked at start, `migrate` as its own step, the start-up and shutdown order with the maps, loopback by default, the host's clock, the watchdog and the console.

### Rejected

None recorded.

## Verification status

| Claim | Basis |
|---|---|
| **The start-up and shutdown order** | Held by the host's and the harness's tests |

## Open questions

- Whether shutdown's wait for the saves is bounded, on [Host lifecycle](Host-lifecycle#known-edges).

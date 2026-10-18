![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781)

The design for what's still to build in the host: starting and stopping the maps. Step 3's first stage built the process, its settings checks, `migrate`, and the start-up and shutdown order, described on [Host](Host) and [Host lifecycle](Host-lifecycle); this page holds the rest. Where the process runs and what a public deployment adds are on [Server core design](Server-core-design#hosting), and [Roadmap](Roadmap) says how far the build has got.

## The idea

### In short

The map scheduler joins the start-up and shutdown order. It starts after the realm owner and before the listeners, and on shutdown every map stops while the scheduler still ticks, so each map hands its characters back to the realm before the owners stop and the host waits for the saves.

### Why

A map holds characters the realm needs back, and a map only runs while the scheduler ticks it. So the maps have to stop before the scheduler does, and the realm has to still be running to take the characters they hand back.

## Decisions

### Locked

**Start-up places the map scheduler** after the realm owner and before the listeners, so no client reaches the world before a map can tick.

**Shutdown stops every map first,** while the scheduler still ticks, so each map hands its characters back on its own last tick. Then the scheduler stops, then the realm and account owners, and the host waits for every queued save to commit.

### Open

- Whether shutdown's wait for the saves should be bounded, so a database that's gone for good can't keep the process from exiting.

### Rejected

None recorded yet.

## Verification status

| Claim | Basis |
|---|---|
| **The order with the maps** | Designed; held by the host's and the harness's tests as it's built |

## Open questions

- None beyond the open decision above. The questions that span systems are on [Server core design](Server-core-design#open-questions).

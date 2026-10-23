![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781)

The design for what's still to build in the map scheduler: a tick and update interval per instance type, heavy maps on dedicated threads from the start, promoting a map that keeps overrunning, and one budget for every scheduler thread. Step 3's second stage built the scheduler, described on [Map scheduler](Map-scheduler) and its references; this page holds the rest, and [Roadmap](Roadmap) says how far the build has got.

## The idea

### In short

A map's tick and update interval come from its instance type, not one setting for every map. Heavy map types start on a dedicated thread, and a pool map that keeps overrunning its tick moves to one until it settles. Pool and dedicated threads together stay within the cores the rest of the server leaves.

### Why

Housing plots and small social instances need far less than a crowded zone, and the few heavy maps, capital cities, raids and warplots, shouldn't wait behind the long tail for a pool thread.

## Decisions

### Locked

**The tick and the update interval are set per instance type,** as data in the world files, with a runtime-settings override per type that takes effect at the next map load. The open world, capitals, dungeons, raids and PvP start at a 25 ms tick and 125 ms updates; housing plots and small social instances at a 125 ms tick and 250 ms updates. All of them get tuned from play at milestone one.

**Heavy map types start on a dedicated thread,** named in data: capital cities, raids, warplots.

**A pool map that keeps overrunning its tick is promoted** to a dedicated thread, and returns to the pool when it settles.

**Pool and dedicated threads together stay within the cores** left after the gateway, the realm and account owners and the garbage collector.

### Knobs

| Knob | Default | Sets |
|---|---|---|
| **The tick and update interval per instance type** | not set yet | Each type's own, overriding `Maps:TickMs` and `Maps:ReplicationEveryTicks` |
| **The overrun count that promotes a map** | not set yet | How many overruns move a pool map to a dedicated thread |

### Open

- Whether PvP needs a shorter update interval is the load test's call.

### Rejected

None recorded for what's left. The scheduler's rejected ideas are on [Map scheduler](Map-scheduler#why-its-built-this-way).

## Verification status

| Claim | Basis |
|---|---|
| **The housing tick rate,** 8 Hz | Chosen. Confirmed by measurement once housing maps run |
| **98% of effect ticks on a multiple of 250 ms** | Counted from the tables; why every tick divides 250 ms |

## Open questions

- **The load test:** how many maps one pool thread carries, and the overrun count that should promote a map.

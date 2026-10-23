![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 1a27ee7](https://img.shields.io/badge/dev-1a27ee7-6e7781)](https://github.com/NexusTomorrow/server/commit/1a27ee7) [![run 2026-10-23](https://img.shields.io/badge/run-2026--10--23-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/39998957267)

What the maps record about their ticks, on the meter `NexusTomorrow.Maps`. How maps are ticked is on [Map scheduler](Map-scheduler).

## The metrics

| Metric | Kind | Unit | Tagged by | Records |
|---|---|---|---|---|
| **`nexustomorrow.map.ticks`** | counter | | world | Each tick a map completes |
| **`nexustomorrow.map.tick.duration`** | histogram | ms | world | How long each tick took |
| **`nexustomorrow.map.tick.allocated`** | histogram | bytes | world | What each tick allocated |
| **`nexustomorrow.map.ticks_skipped`** | counter | | | Deadlines passed over because a tick ran long |
| **`nexustomorrow.map.faults`** | counter | | world, inside a map | A tick that threw, and a handler or timer that threw inside a map |
| **`nexustomorrow.map.dropped`** | counter | | world | Client messages a map read but didn't act on |

The world tag is the world's id. Recording allocates nothing while nothing listens.

## What healthy looks like

At the default 25 ms tick, each map completes 40 ticks a second, `ticks_skipped` stays at or near 0, and a steady tick allocates 0 bytes. [Running a server](Running-a-server#troubleshooting) has how to watch them.

## Known edges

- A fault counted by the scheduler, a whole tick that threw, carries no world tag; faults inside a map do.

## Where the code lives

| Piece | Path |
|---|---|
| The meter and its instruments | `Source/NexusTomorrow.Maps/MapMetrics.cs` |
| Where a tick is measured | `Source/NexusTomorrow.Maps/MapOwner.cs` |

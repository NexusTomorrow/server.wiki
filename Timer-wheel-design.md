![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781)

The design for what's still to build on the timer wheel: cooldowns. Step 3's second stage built the wheel, described on [Timer wheel](Timer-wheel) and [Timer wheel rules](Timer-wheel-rules); this page holds the rest, and [Roadmap](Roadmap) says how far the build has got.

## The idea

### In short

A cooldown is an absolute timestamp, not a countdown, so it stays correct while nothing ticks.

### Why

A creature asleep in an empty cell doesn't tick, and a player can leave and come back. A cooldown stored as the moment it ends is right whenever it's next read, with nothing to advance in between.

## Decisions

### Locked

**Cooldowns are absolute timestamps,** so a creature asleep in an empty cell keeps correct respawns and cooldowns without ticking.

### Open

- Nothing in the design.

### Rejected

None recorded for what's left. The wheel's rejected ideas are on [Timer wheel](Timer-wheel#why-its-built-this-way).

## Verification status

None yet; the combat track's effects and cooldowns are its first users.

## Open questions

- None yet.

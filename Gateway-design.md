![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781)

The design for what's still to build in the gateway: the opcode table's full shape, the limits beyond each opcode's own, the world's flush, and the operations sink. Step 3's first and second stages built the connections, sign-on, the gate, tagged routing to the maps and the gates by verified members, described on [Gateway](Gateway) and its references; this page holds the rest, and [Roadmap](Roadmap) says how far it has got.

## The idea

### In short

The opcode table grows to every opcode the client sends, each row with its own burst and a wider choice of what happens past its limit, and a kill switch an operator flips without a restart. CI holds the table to the client's facts. A session past its overall message rate is dropped, the world flushes once per tick, and what the client reports about itself goes to an operations sink rather than a map.

### Why

The table today holds only the rows the server handles. Each row added is a message the server can be made to read, so the table and its limits have to stay as strict as the gate, and an exploited message has to be stoppable while the server runs.

## Decisions

### Locked

**The opcode table covers every opcode the client sends.** Each row has its own burst beside its rate, and its action past the limit is one of drop, log, kick or ban. The kill switch is flipped through the runtime settings, so an exploited system can be turned off without a restart. CI checks the table against the client facts: every opcode the client sends has a row, and every row's tag is the one the client uses.

**A session past its overall message rate is dropped,** on top of each opcode's own limit.

**In the world, each session flushes once per tick.**

**Client telemetry, bug reports, tickets and surveys go to an operations sink** and never reach a map.

**At login, the account owner also loads the account's entitlements.**

### Knobs

| Knob | Default | Sets |
|---|---|---|
| **Overall message rate per session** | not set yet | The rate past which a session is dropped |

### Open

- Nothing in the design.

### Rejected

None recorded for what's left. The gateway's rejected ideas are on [Gateway](Gateway#why-its-built-this-way).

## Verification status

| Claim | Basis |
|---|---|
| **What each routing tag stands for** | Read from which messages travel under it; not yet established |

## Open questions

- What the `LoginDenied` (`0x063D`) values mean beyond the general one, and what `Kicked` (`0x036A`) carries; until they're read, the gateway sends `LoginDenied`'s general value and `Kicked` with its value at its default.

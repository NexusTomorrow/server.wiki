![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781)

The design for what's still to build in the gateway: routing in-world messages to the maps, gating messages by their verified members, and the opcode table's full shape. Step 3's first stage is built and described on [Gateway](Gateway) and its reference pages; this page holds the rest, and [Roadmap](Roadmap) says how far it has got.

## The idea

### In short

The gateway routes every in-world message to the map its session is in, by the opcode table's row, after checking the client's tag against that row. It admits and sends messages by their verified members, so a message is usable once the members that matter are checked. The opcode table grows to every opcode the client sends, with a kill switch an operator can flip without a restart, and CI holds it to the client's facts.

### Why

Most of the client's messages travel under a routing tag that says where their first check runs, not who owns the result, so the tag alone can't route them. The opcode table decides, and the tag is checked against it. Gating by members lets the core use a message the moment what it sends or reads is verified, instead of waiting for every field.

## How it fits together

```mermaid
flowchart TD
    WC["World connection"] -->|"untagged rows"| RO["Realm owner"]
    WC -->|"tagged, checked"| MO["The session's map"]
    WC -.->|"telemetry, reports"| OPS["Operations sink"]
```

The owners are on [Owners design](Owners-design), and the order the client enters the world in is on [Client protocol](Client-protocol#entering-the-world).

## Decisions

### Locked

**A tagged message is opened, checked, then routed.** `TaggedMessage` (`0x038C`) carries one whole message under a tag. The gateway reads the inner opcode and checks, in order:

| Check | If it fails |
|---|---|
| **The wrapper holds exactly one message, not another wrapper, with nothing left over** | The session ends |
| **The opcode has a row** | Dropped and counted before its body is read; the session carries on |
| **The tag is the row's: a tagged row's message under its own tag, an untagged row's never under one** | The session ends |
| **The opcode isn't switched off, and the gate admits it** | Dropped and counted |

The row, never the tag, names the owner, and the row's priority picks the map's queue. A world message from a session with no map, before entry or after leaving, is dropped and the session carries on.

**Messages are gated by their verified members** (decided 2026-10-18). The gateway handles a client message once its declaration is verified to `Fields`, or, for a row marked to read only verified members, once it's at `Purpose` and every member its handler reads is verified. A message may be sent once it's at `Purpose` and every member the server sets is verified, the rest going as defaults. [Message audit design](Message-audit-design) has the rungs.

**The opcode table covers every opcode the client sends.** Each row has its owner, its priority, its rate limit per session with a burst of its own, and its action past that limit: drop, log, kick or ban. The kill switch is flipped through the runtime settings, so an exploited system can be turned off without a restart. CI checks the table against the client facts: every opcode the client sends has a row, and every row's tag is the one the client uses.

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

| Idea | What killed it |
|---|---|
| **Routing on the client's tag alone** | The client supplies the tag. The opcode table decides, and a tag that disagrees with it disconnects |

## Verification status

| Claim | Basis |
|---|---|
| **The three routing tag values, fixed per opcode** | Established from the client and verified by the message audit |
| **What each tag stands for** | Read from which messages travel under it; not yet established |

## Open questions

- What the `LoginDenied` (`0x063D`) and `Kicked` (`0x036A`) values mean beyond the general ones; until they're read, the gateway sends the general one.

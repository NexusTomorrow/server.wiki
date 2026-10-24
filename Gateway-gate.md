![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2ad749](https://img.shields.io/badge/dev-f2ad749-6e7781)](https://github.com/NexusTomorrow/server/commit/f2ad749) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40118426194)

The checks every client message passes before it reaches a handler, the rate limit among them, and the gate on every message the server sends. The opcode table the gate reads is generated on [Gateway opcode table](Gateway-opcode-table), and how the gate fits the gateway is on [Gateway](Gateway).

## Coming in

### The checks, in order

A message arrives inside a `ClientEnvelope` (`0x0244`), either on its own, nested in a `NestedMessage` (`0x025C`), or under a tag in a `TaggedMessage` (`0x038C`). The gate opens the wrapper, then checks the message inside it:

| Check | If it fails |
|---|---|
| **The envelope is a client envelope, its length is its own, and a nested message's length is its own** | The session ends |
| **A tagged message reads cleanly, with less than a byte left over, and holds an inner opcode** | The session ends |
| **The inner message isn't itself a wrapper** | The session ends |
| **The opcode has a row in the opcode table** | Dropped and counted; the session carries on |
| **It came under its row's tag: a tagged row's message under that tag, an untagged row's under none** | The session ends |
| **The opcode isn't switched off in `DisabledOpcodes`** | Dropped and counted |
| **Its body is within its row's largest body** | The session ends, before the body is read |
| **It's within its row's rate, and the connection takes it** | Past the rate, the row's action; refused by the connection, dropped |
| **Its declaration is verified far enough:** to `Fields`, or to `Purpose` on a row marked to read only verified members | Dropped and counted, never read |
| **Its body reads cleanly, with less than a byte left over** | The session ends |

A dropped message is counted by opcode and reason, and logged at debug level; one dropped for its rate is counted only. A message that reaches its connection but has nowhere to go is dropped the same way: a world message from a session with no map, before entry or after leaving, or a select sent while in the world.

### The opcode table

One row per client message the server admits, each naming the owner it goes to, its tag, its priority, its rate and what happens past it, its largest body, and the rung it's admitted at. No row admits a dormant message, one the client never sends, and a test holds that. The row, never the tag, names the owner, and the row's priority picks the map's queue. [Gateway opcode table](Gateway-opcode-table) lists every row.

### The rate limit

Each session keeps a token bucket per opcode. A row's bucket refills at the row's rate per second, up to one second's worth, and a message takes one token. A message that finds the bucket empty gets the row's action past the limit:

| Action | Does |
|---|---|
| **`drop`** | The message is dropped and counted; the session carries on |
| **`disconnect`** | The session ends |

### Rows read by their verified members

A row may be marked to read only verified members. A message under it is admitted once its declaration is at `Purpose`, because its handler reads only members whose meaning is verified, and the list of those members sits beside the code that reads them, held to the marks by a test. The client's own movement, `ClientMovement` (`0x0637`), and its chat line, `ChatSend` (`0x01C3`), are the two.

## Going out

**Every message the server sends passes the send gate** before it's serialized, once for a message many sessions take. A dormant message never passes, whatever its rung, though a message that holds one as a member is judged on its own. Otherwise a message at `Fields` or beyond passes. One at `Purpose` passes only when every member it sets to anything but its default is marked verified, and the rest stay at their defaults; a marked union passes when its chosen arm's set members are verified, and may choose only its first arm while its selector isn't marked; an unmarked union has to hold its first arm at its defaults. Anything else is refused, and a refused send is an error in our own code: it throws, naming the member that isn't verified, or the message as dormant. A Debug build's developer tools can send below the gate for testing; a Release build carries none of them, and CI checks that no send there skips the gate. A list longer than the client holds is refused too, by the codec as it writes ([Codec declarations](Codec-declarations)).

How a member is marked is on [Codec declarations](Codec-declarations#verified-members).

## Known edges

- The opcode table holds only the rows the server handles so far: pregame, world entry, movement, logout and `/say`.
- `DisabledOpcodes` is read when the server starts, so switching an opcode off takes a restart.
- Past its rate, a row can only drop or disconnect; logging and banning are on [Gateway design](Gateway-design).

## Where the code lives

| Piece | Path |
|---|---|
| The catalog, the opcode table, the decoder and the rate gate | `Source/NexusTomorrow.Gateway/Catalog/` |
| The members the movement and chat handlers read | `Source/NexusTomorrow.Gateway/World/` |
| The send gate's check, generated per declaration | `Source/NexusTomorrow.Network.Codec.Generator/` |
| The kill switch | `Source/NexusTomorrow.Gateway/GatewayOptions.cs` |
| Tests | `Tests/NexusTomorrow.Gateway.Tests/` |

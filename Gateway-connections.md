![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 1ac55c2](https://img.shields.io/badge/dev-1ac55c2-6e7781)](https://github.com/NexusTomorrow/server/commit/1ac55c2) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40067297738)

The login and world connections: the read loop and writer they share, how their keys switch, and what each connection takes and answers. Sign-on is on [Gateway sign-on](Gateway-sign-on), the checks every message passes on [Gateway gate](Gateway-gate), and how the gateway fits together on [Gateway](Gateway).

## A game connection

The login and world connections share one base: a read loop and a single writer.

### In

1. The read loop takes one frame at a time: a 32-bit length that counts itself, a 16-bit opcode, then the body. A frame shorter than its own header or longer than `MaxClientFrameBytes` ends the connection, judged before the body arrives.
2. A transport ping, opcode 0 with a one-byte body, is answered with opcode 1 carrying the same byte. A ping without exactly one byte ends the connection.
3. Every other frame goes through [the gate](Gateway-gate), its rate limit included, then to the connection's handler. The next frame isn't decoded until the handler returns.

### Out

1. An owner or the connection sends a message. It passes the [send gate](Gateway-gate#going-out), and is serialized there and then into a pooled buffer, so the sender may reuse the message at once. A message whose size and contents disagree fails at the send.
2. The serialized message joins the session's bounded outbound queue without waiting. A full queue ends the connection.
3. The one writer drains the queue in order, wraps each message in its envelope under the session's current key, and flushes every 64 queued items and when the queue empties. Each buffer is cleared as it goes back to the pool.

### Keys

**Keys switch between messages.** A key change takes effect on the receive side at once, and on the send side exactly between the messages queued before and after it. Both connections start under the key the build fixes. The world connection switches to the session key as soon as it reads `WorldHello` (`0x058F`), so the client's next message, even in the same read, is decoded under the new key.

## The two connections

| Connection | Takes | Answers |
|---|---|---|
| **Login** | A bare `ServerHello` (`0x0003`) greeting from the server, then one `LoginRequest` (`0x0592`), whose game token it redeems with the account owner. Any other message ends the connection | On a grant, `LoginAccepted` (`0x0591`) and `RealmHandoff` (`0x03DB`): the world's address and port, an echo value, the realm's details and the session key. A wrong build, a database that's unreachable or too many attempts get `LoginDenied` (`0x063D`) with the general result |
| **World** | A greeting inside the world envelope, then `WorldHello` before anything else, whose session key it switches to and redeems | Character select's requests go to the realm owner, and once a character is in the world, its messages go to that character's map. A select sent while in the world is dropped. Closing the connection hands the character back and takes the account offline |

## Known edges

- A logged-in connection has no idle limit yet.

## Where the code lives

| Piece | Path |
|---|---|
| Frames, envelopes and the packet cipher | `Source/NexusTomorrow.Transport/` |
| The connection base, its outbound queue, and the login and world connections | `Source/NexusTomorrow.Gateway/Connections/` |
| The listeners that hand each connection to its class | `Source/NexusTomorrow.Gateway/Kestrel/` |
| Tests | `Tests/NexusTomorrow.Transport.Tests/`, `Tests/NexusTomorrow.Gateway.Tests/` |

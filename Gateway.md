![explanation, committed](https://img.shields.io/badge/explanation-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![main 3bdebd6](https://img.shields.io/badge/main-3bdebd6-6e7781)](https://github.com/NexusTomorrow/server/commit/3bdebd6) [![run 2026-10-18](https://img.shields.io/badge/run-2026--10--18-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/39087772844)

How the gateway works as built: the three client ports, the sign-on exchange, the login and world connections, the gate every message passes, and the limits on all of it. It covers the transport underneath too: frames, envelopes and the packet cipher. In-world routing comes with the map side; the design is on [Gateway design](Gateway-design), and the conversation the client holds is on [Client protocol](Client-protocol).

## The shape

```mermaid
flowchart TD
    C["Client"] -->|"STS, 6600"| STS["Sign-on connection"]
    C -->|"login, 23115"| LC["Login connection"]
    C -->|"world, 24000"| WC["World connection"]
    STS -->|"read salt and verifier"| AD["Account directory"]
    STS -->|"issue a game token"| AO["Account owner"]
    LC -->|"redeem the game token"| AO
    WC -->|"redeem the session key"| AO
    WC -->|"list, create, delete, rename, select"| RO["Realm owner"]
```

Each port has a Kestrel connection handler. A handler takes a slot from the per-address connection limit, refusing past it, and hands the connection to its class.

### A game connection

The login and world connections share one base: a read loop and a single writer.

**In:**

1. The read loop takes one frame at a time: a 32-bit length that counts itself, a 16-bit opcode, then the body. A frame shorter than its own header or longer than `MaxClientFrameBytes` ends the connection, judged before the body arrives.
2. A transport ping, opcode 0 with a one-byte body, is answered with opcode 1 carrying the same byte.
3. Every other frame goes through the gate below, then the rate limit, then the connection's handler. The next frame isn't decoded until the handler returns.

**Out:**

1. An owner or the connection sends a message; one below `Fields` can't be sent at all.
2. It joins the session's bounded outbound queue without waiting. A full queue ends the connection.
3. The one writer drains the queue in order, wraps each message in its envelope under the session's current key, and flushes every 64 messages and when the queue empties.

**Keys switch between messages.** A key change takes effect on the receive side at once, and on the send side exactly between the messages queued before and after it. Both connections start under the key the build fixes. The world connection switches to the session key as soon as it reads `WorldHello`, so the client's next message, even in the same read, is decoded under the new key.

### The gate

Every client message passes the same checks, in order:

| Check | If it fails |
|---|---|
| The frame is a client envelope, its length is its own, and anything nested in it is one already-encoded message | The connection ends |
| The opcode has a row in the opcode table | Dropped and counted; the session carries on |
| The opcode isn't switched off in `DisabledOpcodes` | Dropped and counted |
| The message is declared and verified to `Fields` or beyond | Dropped and counted, never read |
| The body reads cleanly, with less than a byte left over | The connection ends |

A dropped message is counted by opcode and reason, and logged at debug level.

**The opcode table** has one row per client message the first stage admits: login's `LoginRequest` and the world's `WorldHello`, which end the connection past one a second, and character select's six requests, which are dropped past their rate. Every row names the owner the message goes to. A message that travels tagged has no row yet, so it's dropped: that waits for in-world routing.

### Sign-on

Sign-on is a text exchange, a request at a time, on its own connection. It moves through four states, and each request is accepted only in its own:

| State | Accepts | Then |
|---|---|---|
| **New** | Connect | Connected |
| **Connected** | Login start, answered with a salt and the server's public value | Login started |
| **Login started** | Key data, the client's proof | Authenticated on a good proof; back to Connected on a wrong one, so the client may retry |
| **Authenticated** | Login finish, the account list, and a game token request | Stays |

A ping is accepted in any state. Anything else, or anything out of order, ends the connection without an answer.

- **The proof** is SRP6 over SHA-256, with the account name in lower case as its identity, and the client's proof compared in fixed time. After the proof, both directions turn to RC4 under the proof's key. The client's bytes are decrypted from the end of its key data request, including any already read behind it.
- **An unknown account** gets a salt and verifier derived from `UnknownAccountSecret`, stable per name. Its exchange runs exactly like a real one and fails at the proof, so nothing tells an attacker which accounts exist. Looking an account up costs the same work either way.
- **Every refusal** carries the one error the client is known to take for a failed login, and some end the connection after it: a database that's unreachable, too many attempts from one address, or key values out of range.
- **The game token** comes from the account owner once the client asks for it, and the time limit for logging in lifts then.

### Login and world

**The login connection** greets the client with a bare `ServerHello`, takes one `LoginRequest`, and redeems its game token with the account owner. On a grant it sends `LoginAccepted` and `RealmHandoff`: the world's address and port, an echo value, the realm's details and the session key. A wrong build, a database that's unreachable or too many attempts get `LoginDenied` with the general result, and a second `LoginRequest` ends the connection.

**The world connection** greets inside the world envelope, takes `WorldHello` before anything else, switches to the session key and redeems it. After that it takes character select's requests and hands them to the realm owner. Closing it takes the account offline.

### Limits

- **Before a login completes,** every connection has `PreAuthTimeout` to get there. After a grant there's no idle limit yet.
- **Login attempts** are limited per address per minute, IPv4 and its IPv6-mapped form counted as one. A refused attempt doesn't extend the wait.
- **Disconnecting** sends what's already queued, then gives the connection `DisconnectGrace` before closing it by force, so a client that stops reading can't hold it open.
- **No secret is ever logged:** not a password, salt, verifier, game token, session key, RC4 key or account name.
- **At debug level the gateway logs the message flow:** each game message decoded, dropped, malformed or sent, by connection, opcode and type name, never its values, and each refused sign-on request by its method and address, in printable characters and cut at 80. It's off unless `Logging:LogLevel:NexusTomorrow.Gateway` is `Debug`, and costs nothing while off.

## Knobs

| Setting | Default | Sets |
|---|---|---|
| **`Gateway:Sts`**, **`Gateway:Login`**, **`Gateway:World`** | `127.0.0.1` on 6600, 23115 and 24000 | Each listener's address and port; the ports have to differ |
| **`Gateway:WorldPublicAddress`** | `127.0.0.1` | The world address handed to the client, IPv4 |
| **`Gateway:UnknownAccountSecret`** | none, required | At least 32 bytes in base64, the same across restarts |
| **`Gateway:MaxClientFrameBytes`** | 65,536 | The largest frame a client may send, 64 to 1,048,576 |
| **`Gateway:ConnectionsPerAddress`** | 8 | Connections per address on each listener |
| **`Gateway:PreAuthTimeout`** | 30 s | Time to complete a login |
| **`Gateway:OutboundQueueCapacity`** | 4,096 | A session's outbound queue |
| **`Gateway:DisconnectGrace`** | 5 s | Time a disconnecting session gets, 0 to 1 minute |
| **`Gateway:LoginAttemptsPerMinute`** | 10 | Login attempts per address |
| **`Gateway:DisabledOpcodes`** | none | Client opcodes to drop, the kill switch |

Sign-on's header and body caps and the writer's batch of 64 are fixed in code.

## Vocabulary

| Term | Means here |
|---|---|
| **Frame** | One message on the wire: length, opcode, body |
| **Envelope** | The encrypted wrapper a message travels in after the first greeting |
| **Gate** | The checks every client message passes before it reaches a handler |
| **Opcode table** | The list of client messages the gateway admits, each with its owner and rate |

## Known edges

- **After login the client sends a sign-on request the server doesn't know yet,** so the connection ends and the client keeps reconnecting to sign-on. It doesn't stop the login.
- Sign-on answers every refusal with one error, until the client's other codes are verified.
- The opcode table holds pregame rows only; in-world routing comes with the map side.
- A logged-in connection has no idle limit yet.
- Sending still needs `Fields`; the per-member rule for sending ([Message audit design](Message-audit-design#the-test-that-holds-it)) is built with the map side.

## Where the code lives

| Piece | Path |
|---|---|
| Frames, envelopes and the packet cipher | `Source/NexusTomorrow.Transport/` |
| The catalog, the opcode table, the decoder and the rate gate | `Source/NexusTomorrow.Gateway/Catalog/` |
| Sign-on | `Source/NexusTomorrow.Gateway/Sts/` |
| The connection base and the login and world connections | `Source/NexusTomorrow.Gateway/Connections/` |
| Limits and the Kestrel handlers | `Source/NexusTomorrow.Gateway/Limits/`, `Source/NexusTomorrow.Gateway/Kestrel/` |
| Settings | `Source/NexusTomorrow.Gateway/GatewayOptions.cs` |
| SRP6 and RC4 | `Source/NexusTomorrow.Cryptography/` |
| Tests | `Tests/NexusTomorrow.Transport.Tests/`, `Tests/NexusTomorrow.Gateway.Tests/` |

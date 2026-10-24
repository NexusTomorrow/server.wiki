![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2ad749](https://img.shields.io/badge/dev-f2ad749-6e7781)](https://github.com/NexusTomorrow/server/commit/f2ad749) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40118426194)

The limits the gateway holds at its ports, and what it logs. Each limit's setting is on [Host settings](Host-settings#gateway), and a message's own rate limit is on [Gateway gate](Gateway-gate#the-rate-limit).

## At the ports

| Limit | Holds |
|---|---|
| **Connections per address** | Each listener's handler takes a slot from the per-address limit, refuses a connection past it, and hands the rest to their connection class |
| **Frame size** | A frame longer than `MaxClientFrameBytes`, or shorter than its own header, ends the connection, judged before the body arrives |
| **A message's body** | An opcode table row may set a largest body; a message over it ends the session before its body is read ([Gateway gate](Gateway-gate)) |
| **Time to log in** | Every connection has `PreAuthTimeout` to complete a login. After a grant there's no idle limit yet |
| **Login attempts** | Limited per address per minute, IPv4 and its IPv6-mapped form counted as one. A refused attempt doesn't extend the wait |
| **The outbound queue** | A session's queue is bounded and holds each message already serialized, its own or a reference to one it shares with other sessions. A send to a full queue ends the connection, unless its writer has already stopped |
| **Disconnecting** | What's already queued is sent, then the connection gets `DisconnectGrace` before it's closed by force, so a client that stops reading can't hold it open |

## Logging

- **No secret is ever logged:** not a password, salt, verifier, game token, session key, RC4 key or account name.
- **At debug level the gateway logs the message flow:** each game message decoded, dropped, malformed or sent, by connection, opcode and type name, never its values, and each refused sign-on request by its method and address, in printable characters and cut at 80. It's off unless `Logging:LogLevel:NexusTomorrow.Gateway` is `Debug`, and costs nothing while off.
- **At information level, a movement message carrying command 3 or 25** is logged, by connection and the commands it carried ([Gateway connections](Gateway-connections#movement-and-chat)).

## Known edges

- A logged-in connection has no idle limit yet.
- There's no overall message rate per session yet, only each opcode's own ([Gateway design](Gateway-design)).

## Where the code lives

| Piece | Path |
|---|---|
| The connection limit and the login rate limiter | `Source/NexusTomorrow.Gateway/Limits/` |
| The listeners | `Source/NexusTomorrow.Gateway/Kestrel/` |
| The outbound queue and disconnecting | `Source/NexusTomorrow.Gateway/Connections/` |
| The gateway's log messages | `Source/NexusTomorrow.Gateway/GatewayLog.cs` |
| Tests | `Tests/NexusTomorrow.Gateway.Tests/` |

![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-17](https://img.shields.io/badge/verified-2026--10--17-6e7781) [![bootstrap c136cc7](https://img.shields.io/badge/bootstrap-c136cc7-6e7781)](https://github.com/NexusTomorrow/server/commit/c136cc7)

Every message in the MatchingGame area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `c136cc7` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0954` Server0954

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0954` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/MatchingGame/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |

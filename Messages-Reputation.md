![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev b0e85ca](https://img.shields.io/badge/dev-b0e85ca-6e7781)](https://github.com/NexusTomorrow/server/commit/b0e85ca)

Every message in the Reputation area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `b0e85ca` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0178` Server0178

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0178` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x01A5` Server01A5

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01A5` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 32 | float |

### `0x0885` Server0885

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0885` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 14 | unsigned |

### `0x08D7` Server08D7

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x08D7` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 14 | unsigned |
| `Unknown2` | 32 | float |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Reputation/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |

![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 088145a](https://img.shields.io/badge/dev-088145a-6e7781)](https://github.com/NexusTomorrow/server/commit/088145a)

Every message in the Fortune area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `088145a` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x03CF` Server03CF

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03CF` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |
| `Unknown1` | 3 | unsigned |
| `Unknown2[0]` | 1 | unsigned |
| `Unknown2[1]` | 1 | unsigned |
| `Unknown2[2]` | 1 | unsigned |

### `0x03D0` Server03D0

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03D0` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |

### `0x03D1` Server03D1

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03D1` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |
| `Unknown1[0]` | 2 | unsigned |
| `Unknown1[1]` | 2 | unsigned |
| `Unknown1[2]` | 2 | unsigned |
| `Unknown2[0]` | 32 | unsigned |
| `Unknown2[1]` | 32 | unsigned |
| `Unknown2[2]` | 32 | unsigned |
| `Unknown3[0]` | 1 | unsigned |
| `Unknown3[1]` | 1 | unsigned |
| `Unknown3[2]` | 1 | unsigned |

### `0x03D2` Server03D2

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03D2` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 32 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 5 | unsigned |
| `Unknown1[].Unknown1` | 32 | unsigned |
| `Unknown2 count` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown2 count` |
| `Unknown2[]` | 32 | float |
| `Unknown3 count` | 32 | unsigned |
| `Unknown3` | | array, counted by `Unknown3 count` |
| `Unknown3[]` | 32 | float |

## Client to server

### `0x03CD` Client03CD

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03CD` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x03D3` Client03D3

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03D3` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x03D4` Client03D4

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03D4` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0793` Client0793

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0793` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Fortune/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |

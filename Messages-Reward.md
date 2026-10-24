![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 5d51533](https://img.shields.io/badge/dev-5d51533-6e7781)](https://github.com/NexusTomorrow/server/commit/5d51533)

Every message in the Reward area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `5d51533` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x07C7` Server07C7

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07C7` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 3 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown2` | 32 | unsigned |
| `Unknown0.Unknown3` | 8 | unsigned |
| `Unknown0.Unknown4` | 32 | unsigned |

### `0x07C8` Server07C8

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07C8` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 3 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown2` | 32 | unsigned |
| `Unknown0[].Unknown3` | 8 | unsigned |
| `Unknown0[].Unknown4` | 32 | unsigned |

### `0x07C9` Server07C9

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07C9` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 3 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown2` | 32 | unsigned |
| `Unknown0.Unknown3` | 8 | unsigned |
| `Unknown0.Unknown4` | 32 | unsigned |

### `0x07CA` Server07CA

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07CA` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 32 | unsigned |
| `Unknown0[].Unknown1` | 14 | unsigned |
| `Unknown0[].Unknown2` | 32 | float |
| `Unknown0[].Unknown3` | 8 | unsigned |
| `Unknown0[].Unknown4` | 32 | unsigned |

### `0x07CB` Server07CB

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07CB` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 3 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown2` | 32 | unsigned |
| `Unknown0.Unknown3` | 8 | unsigned |
| `Unknown0.Unknown4` | 32 | unsigned |

### `0x07CD` Server07CD

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07CD` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown2[0]` | 8 | unsigned |
| `Unknown0.Unknown2[1]` | 8 | unsigned |
| `Unknown0.Unknown2[2]` | 8 | unsigned |
| `Unknown0.Unknown2[3]` | 8 | unsigned |
| `Unknown0.Unknown3` | 32 | unsigned; counts `Unknown0.Unknown5` |
| `Unknown0.Unknown4` | 32 | unsigned |
| `Unknown0.Unknown5` | | array, counted by `Unknown0.Unknown3` |
| `Unknown0.Unknown5[]` | 32 | unsigned |
| `Unknown0.Unknown6` | 1 | unsigned |

### `0x07D0` Server07D0

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07D0` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

### `0x07D3` Server07D3

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07D3` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown2[0]` | 8 | unsigned |
| `Unknown0[].Unknown2[1]` | 8 | unsigned |
| `Unknown0[].Unknown2[2]` | 8 | unsigned |
| `Unknown0[].Unknown2[3]` | 8 | unsigned |
| `Unknown0[].Unknown3` | 32 | unsigned; counts `Unknown0[].Unknown5` |
| `Unknown0[].Unknown4` | 32 | unsigned |
| `Unknown0[].Unknown5` | | array, counted by `Unknown0[].Unknown3` |
| `Unknown0[].Unknown5[]` | 32 | unsigned |
| `Unknown0[].Unknown6` | 1 | unsigned |

### `0x07D5` Server07D5

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07D5` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2[0]` | 8 | unsigned |
| `Unknown2[1]` | 8 | unsigned |
| `Unknown2[2]` | 8 | unsigned |
| `Unknown2[3]` | 8 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 1 | unsigned |

### `0x092C` Server092C

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x092C` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 8 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 6 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown2` | 2 | unsigned; selects `Unknown0[].Unknown3` |
| `Unknown0[].Unknown3` | | union, selected by `Unknown0[].Unknown2` |
| `Unknown0[].Unknown3(0)` | | when `Unknown0[].Unknown2` is 0 |
| `Unknown0[].Unknown3(0).Unknown0` | 32 | float |
| `Unknown0[].Unknown3(1)` | | when `Unknown0[].Unknown2` is 1 |
| `Unknown0[].Unknown3(1).Unknown0` | 32 | unsigned |
| `Unknown0[].Unknown3(2)` | | when `Unknown0[].Unknown2` is 2 |
| `Unknown0[].Unknown3(2).Unknown0` | 32 | float |
| `Unknown0[].Unknown4 count` | 8 | unsigned |
| `Unknown0[].Unknown4` | | array, counted by `Unknown0[].Unknown4 count` |
| `Unknown0[].Unknown4[].Unknown0` | 4 | unsigned |
| `Unknown0[].Unknown4[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown4[].Unknown2` | 2 | unsigned; selects `Unknown0[].Unknown4[].Unknown3` |
| `Unknown0[].Unknown4[].Unknown3` | | union, selected by `Unknown0[].Unknown4[].Unknown2` |
| `Unknown0[].Unknown4[].Unknown3(0)` | | when `Unknown0[].Unknown4[].Unknown2` is 0 |
| `Unknown0[].Unknown4[].Unknown3(0).Unknown0` | 32 | float |
| `Unknown0[].Unknown4[].Unknown3(1)` | | when `Unknown0[].Unknown4[].Unknown2` is 1 |
| `Unknown0[].Unknown4[].Unknown3(1).Unknown0` | 32 | unsigned |
| `Unknown0[].Unknown4[].Unknown3(2)` | | when `Unknown0[].Unknown4[].Unknown2` is 2 |
| `Unknown0[].Unknown4[].Unknown3(2).Unknown0` | 32 | float |

## Client to server

### `0x07CC` Client07CC

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07CC` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x07CE` Client07CE

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07CE` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x07CF` Client07CF

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07CF` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Reward/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
